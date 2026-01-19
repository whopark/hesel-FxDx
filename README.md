# Rib Fracture AI Analysis Platform

## Project Overview
- **Name**: Rib Fracture AI Analysis Platform
- **Goal**: Clinical-grade AI 보조 늑골 골절 진단 지원 시스템
- **Features**: DICOM 영상 분석, ICD-10/SNOMED CT 코딩, HL7/FHIR 호환, HIPAA/GDPR 준수

## URLs
- **Development**: https://3000-i6pinwgbvavkjgwqgj31t-02b9cc79.sandbox.novita.ai
- **API Status**: https://3000-i6pinwgbvavkjgwqgj31t-02b9cc79.sandbox.novita.ai/api/status

## 주요 기능

### 1. Clinical Analysis (임상 분석)
- 단일 DICOM/방사선 영상 업로드 및 AI 분석
- 실시간 골절 감지 (위치, 유형, 심각도)
- 신뢰도 점수 (Confidence scoring)
- 이미지 품질 평가 (히스토그램 균등화, 대비, 선명도)

### 2. Batch Processing (배치 처리)
- 다중 DICOM 파일 동시 처리
- 전체 스터디/폴더 분석
- 배치 요약 통계

### 3. Analytics Dashboard (분석 대시보드)
- 일일 검사 볼륨 추이
- 병리 분포 (Normal → Critical)
- 골절 위치 분포 (Rib 1-12, Left/Right)
- 모델 성능 메트릭 (Sensitivity, Specificity, PPV, NPV, AUC)

### 4. Quality Control (품질 관리)
- 대기 중인 검토 큐
- 방사선과 전문의 검증 워크플로우
- 플래그 케이스 관리
- 수정 피드백 시스템

### 5. 보고서 생성
- 구조화된 임상 보고서
- PDF/Markdown 내보내기
- PACS 전송 (구조만 구현)
- HL7/FHIR 형식 지원

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/status` | GET | AI 모델 상태 및 시스템 정보 |
| `/api/analyze` | POST | 단일 영상 분석 (FormData: image, patientId, studyId) |
| `/api/batch-analyze` | POST | 배치 영상 분석 (FormData: images[], patientId, studyId) |
| `/api/report/generate` | POST | 임상 보고서 생성 |
| `/api/codes/icd10` | GET | ICD-10-CM 코드 목록 |
| `/api/codes/snomed` | GET | SNOMED CT 코드 목록 |
| `/api/analytics` | GET | 분석 대시보드 데이터 |
| `/api/qc/pending` | GET | 품질 관리 대기 큐 |
| `/api/qc/validate` | POST | 케이스 검증 |
| `/api/settings` | GET/POST | 시스템 설정 |

## Data Architecture

### Analysis Result Structure
```typescript
interface AnalysisResult {
  studyId: string;
  patientId: string;
  findings: Finding[];          // 감지된 골절 목록
  severity: SeverityLevel;      // Normal | Mild | Moderate | Severe | Critical
  overallConfidence: number;    // 전체 신뢰도 (0-1)
  icd10Codes: ICD10Code[];      // ICD-10-CM 코드
  snomedCodes: SNOMEDCode[];    // SNOMED CT 코드
  imageQuality: ImageQuality;   // 이미지 품질 평가
  clinicalNotes: string[];      // 임상 소견
  recommendations: string[];    // 권고사항
}
```

### ICD-10-CM 지원 코드
- **S22.31XA** - 단일 늑골 골절 (우측)
- **S22.32XA** - 단일 늑골 골절 (좌측)
- **S22.41XA** - 다발성 늑골 골절 (우측)
- **S22.42XA** - 다발성 늑골 골절 (좌측)
- **S22.43XA** - 양측성 늑골 골절
- **S22.5XXA** - Flail chest
- **M84.48XA** - 병적 골절
- **M84.38XA** - 스트레스 골절

### SNOMED CT 지원 코드
- **33737001** - Fracture of rib
- **208305000** - Closed fracture of rib
- **269170008** - Multiple fractures of ribs
- **19274003** - Flail chest
- **36118008** - Pathological fracture
- **240221008** - Stress fracture
- **441456007** - Displaced fracture

## Tech Stack
- **Backend**: Hono Framework (TypeScript)
- **Frontend**: Tailwind CSS + Chart.js + FontAwesome
- **Platform**: Cloudflare Workers/Pages
- **Compliance**: HIPAA, GDPR, HL7/FHIR Ready

## 사용자 가이드

### 영상 분석 방법
1. **Clinical Analysis** 탭에서 DICOM 파일 업로드
2. 환자 ID 및 스터디 ID 입력 (선택사항)
3. "Run AI Analysis" 버튼 클릭
4. 결과 확인: 골절 위치, 유형, 심각도, ICD-10 코드
5. 보고서 생성 및 내보내기

### 배치 처리 방법
1. **Batch Processing** 탭에서 여러 파일 선택
2. "Start Batch Analysis" 클릭
3. 진행 상황 및 결과 확인
4. 배치 요약 통계 검토

### 품질 관리 워크플로우
1. **Quality Control** 탭에서 대기 큐 확인
2. 케이스별 AI 소견 검토
3. "Validate" 또는 "Correct" 선택
4. 방사선과 전문의 소견 입력

## Deployment
- **Platform**: Cloudflare Pages
- **Status**: ✅ Active (Development)
- **Last Updated**: 2026-01-19

## 개발 명령어
```bash
# 개발 서버 실행
npm run dev

# 빌드
npm run build

# 샌드박스 개발 (wrangler)
npm run dev:sandbox

# 배포
npm run deploy
```

## Disclaimer
이 AI 보조 분석 시스템은 임상 의사결정을 지원하기 위한 것이며, 전문 의료진의 판단을 대체할 수 없습니다. 모든 소견은 자격을 갖춘 영상의학과 전문의의 검증을 받아야 합니다.
