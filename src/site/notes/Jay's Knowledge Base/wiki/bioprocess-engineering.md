---
{"dg-publish":true,"permalink":"/jay-s-knowledge-base/wiki/bioprocess-engineering/","dg-note-properties":{}}
---


# 바이오프로세스 공학

## 개요

바이오프로세스 공학(Bioprocess Engineering)은 미생물 기반 제품의 대량 생산을 위한 배양(fermentation), 정제(downstream processing), 제형화(formulation) 기술을 포괄하는 분야이다. 차세대 프로바이오틱스(NGP) 및 LBP 개발에서는 절대혐기성(strict anaerobe) 균주의 고농도 배양(high-cell-density culture), 효율적인 바이오매스 회수, 생균 안정성 확보가 핵심 공정 과제이다.

*Akkermansia muciniphila*의 경우, 전통적인 정치배양(static culture) 대비 in vitro bionic intestinal reactor를 활용한 동적배양(dynamic culture)에서 바이오매스가 44.36% 향상되었으며(BPM 배지 기준 1.92 g/L 달성), 뮤신 함유 배지에서의 성장 대사 및 형태 변화가 상세히 규명되었다 (Li 2021). 뮤신 고갈 조건에서는 뮤신 분해 효소 유전자의 발현이 상향 조절되고, 세포외 소포(extracellular vesicles) 생산이 증가하는 등 프로바이오틱 특성이 변화한다 (Shin 2019). 산업 생산용으로는 동물유래 성분이 없는 food-grade 배지가 요구되며, 게놈 스케일 대사 모델 기반 defined minimal medium 설계(GlcNAc 필수성 규명, Ark 2018), 식물성 배지에서의 오믹스 검증(Geerlings 2024), 고밀도 배양(HCD) 전략(Wu 2023)이 차례로 보고되었다.

고농도 배양 공정(HCD process)의 clarification(정제 전 고형분 제거) 단계에서는 기존 fed-batch 공정(< 100 g/L WCW) 대비 100 million cells/mL 이상의 초고밀도 조건에서 바이오매스 로딩 용량과 제품 회수율의 한계가 발생한다. 유동층 원심분리기(fluidized bed centrifuge)와 같은 단회용(single-use) 기술이 대안으로 제시되고 있으며 (Saballus 2021), 관형 보울 원심분리기(tubular bowl centrifuge)는 미세 입자 및 생물학적 세포의 고효율 분리에 적합한 것으로 평가된다 (Spelter 2010). 이러한 분리 공정 기술은 NGP 균주의 산업적 스케일업에 직접 적용 가능하다.

## 주요 내용/기전

- **In vitro 장내 반응기**: bionic intestinal reactor를 이용한 *A. muciniphila* 동적 배양으로 바이오매스 44.36% 향상. BHI, BPM(BHI + porcine mucin) 등 5종 배지 비교 평가. 동적 배양 조건이 균주의 성장, 대사산물(SCFA 포함), 형태에 미치는 영향 분석 (Li 2021)
- **뮤신 고갈 반응**: *A. muciniphila*에서 뮤신 고갈 시 뮤신 분해 효소 유전자 발현 상향 조절, 세포외 단백질 발현 변화, 장 항상성(intestinal homeostasis) 및 장벽 완전성 조절 기전 규명. 전사체(transcriptome) 분석 기반 (Shin 2019)
- **고농도 배양 정제(HCD clarification)**: 100 million cells/mL 수준의 초고밀도 단클론 항체 공정에서 단회용 유동층 원심분리기(single-use fluidized bed centrifuge) 적용. 기존 기술 대비 높은 바이오매스 로딩 용량과 제품 회수율 확보 (Saballus 2021)
- **관형 보울 원심분리**: 미세 입자 및 생물학적 세포 분리를 위한 관형 보울 원심분리기의 고원심력(high centrifugal force) 활용. 나노스케일 소재 분리 및 반연속(semibatch) 운전 최적화 (Spelter 2010)
- **유세포 분석(Flow cytometry) 기반 균수 측정**: 프로바이오틱스 및 포스트바이오틱스의 분석법으로 유세포 분석 활용, 전통적 CFU 측정법 대비 신속하고 비용 효율적인 균수 열거(enumeration) 워크플로우 제시 (Boyte 2023, Bolzon 2024)
- **살균 *A. muciniphila* MucT 절대균수 정량 프로토콜**: 고밀도·표준화 산업 배치 대상으로 flow cytometry 기반 절대균수(absolute counting) 프로토콜 최적화. 동결건조 세포의 재수화 조건 및 희석액 선택으로 세포 응집(aggregate) 최소화 → 현미경 계수 대비 낮은 CV 달성. 고밀도 배치에서 목표 세포 용량의 표준화 배치까지 이어지는 생산 공정 전반에 대한 **mass balance 검증**에 적용. 6개 독립 실험실 ring test 결과: 평균 CV 12.3~24.1%, 최대 Z-score 2.64 → 다른 포스트바이오틱에도 이식 가능한 신속·재현성·정확성 있는 정량법으로 평가 (Arioli 2025)
- **장기 배양 시 게놈 안정성**: *A. muciniphila* MucT(ATCC BAA-835 / DSM 22959) 표준 균주가 장기 배양(long-term culturing) 조건에서도 게놈 안정성을 유지함이 확인됨. NGP 산업 스케일업의 핵심 우려인 **계대 배양 누적에 따른 유전자형 표류(drift)** 가능성에 대한 안전 근거로, MCB/WCB 일관성과 release specification 설정에 직접 적용 (Ligthart 2026, *Microbiology Spectrum*)
- **defined minimal medium 모델 설계**: *A. muciniphila* 게놈 스케일 대사 모델과 mucin 조성으로부터 합성 최소배지를 설계. GlmS 부재 → Fru6P에서 GlcN6P를 형성하지 못해 **N-acetylglucosamine(GlcNAc) 첨가가 성장에 필수**임을 규명, 갱신된 모델로 합성배지 성장 예측 정확도 확보. 산업 배지 처방·배지 비용 최적화·재현성 있는 release의 분자적 기반 (Ark 2018, *Microbial Biotechnology*) → 상세 [[Jay's Knowledge Base/wiki/akkermansia-muciniphila\|akkermansia-muciniphila]]
- **food-grade 식물성 배지 + 오믹스 검증**: 동물유래·알레르겐 없는 식물 기반 배지에서 GlcNAc:glucose 비율을 달리한 배치 반응기 배양. mucin 배지 대비 OD600·세포 신장 증가, 전사체·프로테옴상 glycosyltransferase·신호·스트레스 반응 차이는 있으나 성장 저해 없음 → **치료용 고수율 생산을 위한 animal-free 배지 플랫폼 실증** (Geerlings 2024, *Microbiome Research Reports*)
- **고밀도 배양(HCD) 전략**: *A. muciniphila* 고세포밀도 배양 전략과 잠재 대사 경로 분석 → 비용 효율적 산업 생산 플랫폼 설계의 핵심 (Wu 2023, *Microbiology Spectrum*)
- **프로바이오틱 균주의 산업/장내 스트레스 하 게놈 무결성**: *L. rhamnosus* GG를 ~1,000세대 실험적 진화시킨 결과, 무스트레스·염 스트레스에서는 안정적이나 **담즙·반복 전단(shear) 스트레스에서 IS element 활성화로 mucus-binding SpaCBA pilus 유전자 클러스터가 결실**되고 DNA polymerase 변이 mutator 계통도 출현. 산업 제조(ex vivo)·장관(in vivo) 스트레스가 프로바이오틱 기능 표현형의 안정성을 좌우함을 입증 → 균주 stability 평가·공정 스트레스 설계의 일반 원리 (Douillard 2016, *Applied and Environmental Microbiology*; cf. Ligthart 2026의 *A. muciniphila* 게놈 안정성과 대비)
- **스트레스 priming을 통한 균주 강건성(robustness) 확보**: 가벼운 사전 스트레스(stress priming)에 미생물을 노출시키면 이후의 강한 스트레스(triggering)에 대한 생존율이 향상된다. 34개 연구·250+ 시험의 메타분석 결과, priming된 미생물의 생존율은 비-priming 대비 **약 10배 높았으며**, 효과 크기는 미생물 분류군·스트레스 유형 등 조절변수에 의존 ([[Jay's Knowledge Base/raw/84-andradelinares-2016-microbial-stress-priming-a-metaanalysis\|Andrade-Linares 2016, *Environ. Microbiol.*]]). 신경계 없는 생물(세균·진균·식물)에서도 스트레스 자극의 경험·기억으로 표현형을 미리 대비시키는 priming 개념틀이 정립되어 있어 ([[Jay's Knowledge Base/raw/85-hilker-2016-priming-and-memory-of-stress-responses-in-organi\|Hilker 2016, *Biol. Rev.*]]), 발효·동결건조·위장관 통과 등 공정·생체 스트레스에 대한 프로바이오틱/LBP 균주의 내성을 사전 적응으로 강화하는 전략의 일반 원리를 제공한다. 단, 반복적 강(强)스트레스는 게놈 무결성 손실(상기 Douillard 2016)을 유발할 수 있어 priming 강도·횟수의 공정 설계 최적화가 필요하다. 균주별 사전 적응 적용 사례는 [[Jay's Knowledge Base/wiki/probiotics-prebiotics-postbiotics\|probiotics-prebiotics-postbiotics]] 참조
- **산소 민감성 극복**: 절대혐기성 NGP 균주의 산업적 생산에서 산소 노출 최소화를 위한 공정 설계, 혐기 챔버(anaerobic chamber) 기반 배양 및 제형화 전략
- **알지네이트 마이크로캡슐화로 산소 내성·저장 안정성 확보 (Quah 2026)**: *A. muciniphila*는 호기 노출이 지속되면 생존율이 검출한계 이하로 급감하나, **sodium alginate + resistant starch 압출(extrusion) 마이크로캡슐화**로 자유세포(free cell) 대비 저장 중 안정성·생존율이 유의하게 향상됐다. 비영양 환경에서 저온이 생존에 유리, sodium citrate 농도는 비드 용해에는 영향하나 생존 세포 수에는 무영향 → **산소 민감성 NGP의 안정적 경구 전달 시스템** 설계 근거. 대장암(CRC) 중재 응용을 겨냥 ([[Jay's Knowledge Base/raw/534-quah-2026-microencapsulation-strategy-for-aerobic-cultivation-of\|raw/534-quah-2026-microencapsulation-strategy-for-aerobic-cultivation-of]]; cf. [[Jay's Knowledge Base/wiki/microbiome-cancer-immunotherapy\|microbiome-cancer-immunotherapy]])
- **⚑ 2성분 부형제 동결건조로 cold chain 의존성 제거 — *L. crispatus* 「극한내성형」 제형 (Biggs 2026, 원문 확인)**: 위 Quah 2026이 캡슐화로 **산소** 민감성을 다룬 데 이어, **열 안정성**을 정면으로 공략해 **냉장 유통 없이도 생존 균이 검출되는 수준**을 달성한 사례다 (Biggs et al., 2026, *Science Translational Medicine* 18, eaea0984, DOI 10.1126/scitranslmed.aea0984, [[Jay's Knowledge Base/raw/691-biggs-2026-stabilization-of-lactobacillus-crispatus-by-an\|raw/691-biggs-2026-stabilization-of-lactobacillus-crispatus-by-an]]). 세균성 질염(BV)용 *Lactobacillus crispatus* LBP를 대상으로 하지만, **공정·제형 전략 자체는 균종을 넘어 일반화 가능한 플랫폼**으로 제시된다.
  - **스크리닝 규모**: **FDA 승인 GRAS 화합물·식품첨가물·질내 투여 이력 소재 479종** 라이브러리를 균체와 1:1로 혼합, 농도 3수준으로 **총 1,437개 제형**을 동결건조 후 1차 스크리닝. 통상 임상 동결보호제인 **trehalose와 동등 이상인 부형제 14종**을 동정하고, 정규화 생존율 0.8 컷오프로 1차 히트 49종을 선별 → 조합 최적화
  - **🔴 핵심 성과 — 60°C에서 2개월 초과**: 최종 선정된 **2성분 제형 A**(potassium gluconate(PG) + 염기성 아미노산 계열 부형제 LH ※ LH의 전체 명칭은 추출 텍스트에서 확인되지 않음)는 **60°C 보관에서 2개월을 넘겨 생존 균이 검출**됐고, 37°C에서도 안정성 향상이 관찰됐다. 반면 **trehalose 기반 대표 임상 제형은 60°C에서 1주 후 생존 균이 검출되지 않았다**. 6개월 노출 후 외관상으로도 임상 대조 제형은 캐러멜화·탄화가 나타난 반면 조합 제형에서는 관찰되지 않았다
  - **기전 특성분석**: DSC-FTIR상 **수소결합·정전기적 상호작용 네트워크 형성과 유리전이온도(Tg) 상승**, 상전이 온도가 통상 당류 동결보호제 및 PG 단독의 보고 융점보다 높음, SEM·XRD상 **결정성 매트릭스 구조에 표면 노출 균체 최소화**. 저자들은 **염기성 아미노산 + 하이드록시 카르복실산 조합**이 단백질 동결건조 보호에서 알려진 기전과 유사할 것으로 해석한다 (PG는 하이드록시 모노카르복실산인 gluconic acid의 염)
  - **다운스트림 공정 내성 (CMC 관점에서 가장 직접적)**: 제형 A는 부형제가 2종뿐이어서 임상 대조 제형보다 **밀도가 낮아 g당 생존 균수가 더 높다**. **밀링(milling) 전 과정에서 대조 제형 대비 1.5-log 높은 생존율**을 유지했고, 습식 조립(wet granulation)에서는 isopropanol의 항균성 때문에 큰 감소가 불가피했으나 **제형 A 2.5-log 감소 vs 대조 3.4-log 감소**(p<0.0001)로 우위. 배치 재현성도 확인
  - **병용 부형제 선별**: 같은 파이프라인을 병원체 억제 쪽으로 돌려 *G. vaginalis*·*E. coli*·*L. iners*·*C. albicans*를 억제하면서 ***L. crispatus*는 억제하지 않는 화합물 7종**을 479종에서 추려냈고, 최종적으로 **boric acid와 oleic acid(OA)** 가 역가·선택성에서 최적
  - **전달 제형 확장과 in vivo**: 캡슐·정제·**oleogel·질내 링(IVR)** 에 탑재 가능했고(제형 A 기준 약 **2×10⁹ CFU/g** 수준 유지), **미분만성 양(ewe) 모델**에 2×10⁹ CFU 투여 시 **무제형 대조는 48시간 만에 검출 불가**였으나 제형 A 분말과 OA oleogel은 **1주 이상 검출**(oleogel 1마리는 2주째도 검출). 전 군에서 질벽 염증 소견 없음. 단 **IVR은 3일까지 높게 검출된 뒤 5일 이후 급감**했고, 7일째 회수 시 **분비물 역충전과 표면 생물막·*E. coli*/*E. faecalis*/*K. pneumoniae* 증가**가 확인돼 추가 최적화 과제로 남았다
  - **⚠️ 저자 명시 한계**: **ICH 준수 안정성 시험(온습도 사이클)은 아직 수행되지 않았다.** 양 모델은 질내 미생물총이 *Lactobacillus* 우점이 아니고 pH가 약 6.7로 중성에 가까워 **정착(engraftment) 평가에는 부적합**하며, 안전성·방출동태의 중간 단계 모델로만 유효하다. PG·LH는 **경구 안전성은 확립됐으나 질내 투여 이력은 없다**. 검출은 **qPCR 기반이어서 생균과 사균을 구분하지 못한다**. BV 임상 종결점(정착·*Lactobacillus* 우점 회복·점막 염증·재발 감소)은 평가되지 않았다
  - **자금·🔴 COI**: Gates Foundation 등 지원. **본 연구를 포괄하는 특허 출원(「Formulations for stabilizing *Lactobacillus* and *Bifidobacterium* strains」, PCT/US2025/036107)이 제출**되어 있고, 저자들이 Sutol Bio·LUCA Biologics·Seco Bio 등에 지분·창업자·자문 이해관계를 보유 — **제형 A를 자유롭게 모방 적용하기 전 특허 범위 검토가 필요**하다
  - 💡 **헬스바이옴 관점 (본 문서의 해석)**: ① 특허 청구항이 ***Lactobacillus*와 *Bifidobacterium*** 안정화를 명시하므로 *Akkermansia*는 문언상 대상이 아닐 수 있으나, **부형제 조합 자체에 권리가 걸릴 여지**가 있어 자사 동결건조 처방 설계 시 선행기술·침해 검토가 선행돼야 한다. ② 방법론적으로 더 즉시 유용한 것은 **「GRAS·식품첨가물 479종 라이브러리 × 농도 3수준 고속 스크리닝」이라는 접근법 자체**다 — 사균형 포스트바이오틱은 생존율 제약이 없으므로 같은 파이프라인을 **활성 성분 보존(Amuc_1100 등 단백질 무결성·대사체 프로파일)** 기준으로 돌릴 수 있다. ③ **밀링·습식조립 내성을 log 단위로 비교 제시**한 점은 [[Jay's Knowledge Base/wiki/lbp-regulatory-cmc\|CMC 문서화]]에서 공정 적합성을 입증하는 데이터 포맷의 좋은 선례다. ④ 단, 본 연구의 「생존」은 **생균 LBP의 요건**이며 살균형 제품에는 그대로 적용되지 않는다 — 자사 제품군에서는 **생존율이 아니라 효능 지표 성분의 안정성**으로 종결점을 바꿔 읽어야 한다
- **스케일업 고려사항**: 실험실 규모에서 산업 규모로의 전환 시 배양 조건 일관성, 배지 원료 관리, 무균 조작(aseptic processing), GMP 준수 등이 핵심 과제

## 관련 raw/ 소스

- [[Jay's Knowledge Base/raw/84-andradelinares-2016-microbial-stress-priming-a-metaanalysis\|raw/84-andradelinares-2016-microbial-stress-priming-a-metaanalysis]] — 스트레스 priming의 미생물 생존율 ~10배 향상 메타분석
- [[Jay's Knowledge Base/raw/85-hilker-2016-priming-and-memory-of-stress-responses-in-organi\|raw/85-hilker-2016-priming-and-memory-of-stress-responses-in-organi]] — 신경계 없는 생물의 스트레스 priming·기억 개념틀
- [[Jay's Knowledge Base/raw/100-saballus-2021-a-novel-clarification-approach-for-intensified\|raw/100-saballus-2021-a-novel-clarification-approach-for-intensified]]
- [[Jay's Knowledge Base/raw/101-spelter-2010-processing-of-dispersions-containing-fine-parti\|raw/101-spelter-2010-processing-of-dispersions-containing-fine-parti]]
- [[Jay's Knowledge Base/raw/241-li-2021-study-of-growth-metabolism-and-morphology-of-akkerma\|raw/241-li-2021-study-of-growth-metabolism-and-morphology-of-akkerma]]
- [[Jay's Knowledge Base/raw/242-shin-2019-elucidation-of-akkermansia-muciniphila-probiotic-t\|raw/242-shin-2019-elucidation-of-akkermansia-muciniphila-probiotic-t]]
- [[Jay's Knowledge Base/raw/244-shin-2019-elucidation-of-akkermansia-muciniphila-probiotic-t\|raw/244-shin-2019-elucidation-of-akkermansia-muciniphila-probiotic-t]]
- [[Jay's Knowledge Base/raw/290-boyte-2023-probiotic-and-postbiotic-analytical-methods-a-per\|raw/290-boyte-2023-probiotic-and-postbiotic-analytical-methods-a-per]]
- [[Jay's Knowledge Base/raw/291-bolzon-2024-a-streamlined-workflow-for-a-fast-and-cost-effec\|raw/291-bolzon-2024-a-streamlined-workflow-for-a-fast-and-cost-effec]]
- [[Jay's Knowledge Base/raw/488-arioli-2025-quantification-of-pasteurized-akkermansia-muciniphila\|raw/488-arioli-2025-quantification-of-pasteurized-akkermansia-muciniphila]]
- [[Jay's Knowledge Base/raw/506-ligthart-2026-high-stability-of-the-genome-of-akkermansia\|raw/506-ligthart-2026-high-stability-of-the-genome-of-akkermansia]]
- [[Jay's Knowledge Base/raw/522-douillard-2016-polymorphisms-chromosomal-rearrangements-and-mutator\|raw/522-douillard-2016-polymorphisms-chromosomal-rearrangements-and-mutator]]
- [[Jay's Knowledge Base/raw/523-geerlings-2024-omics-based-analysis-of-akkermansia-muciniphila\|raw/523-geerlings-2024-omics-based-analysis-of-akkermansia-muciniphila]]
- [[Jay's Knowledge Base/raw/525-ark-2018-modeldriven-design-of-a-minimal-medium-for-akkermansia\|raw/525-ark-2018-modeldriven-design-of-a-minimal-medium-for-akkermansia]]
- [[Jay's Knowledge Base/raw/526-wu-2023-strategies-for-high-cell-density-cultivation-of\|raw/526-wu-2023-strategies-for-high-cell-density-cultivation-of]]
- [[Jay's Knowledge Base/raw/534-quah-2026-microencapsulation-strategy-for-aerobic-cultivation-of\|raw/534-quah-2026-microencapsulation-strategy-for-aerobic-cultivation-of]] — 알지네이트(+resistant starch) 마이크로캡슐화로 산소 민감 *A. muciniphila*의 호기 생존·저장 안정성 향상, CRC 전달 시스템 응용
- [[Jay's Knowledge Base/raw/691-biggs-2026-stabilization-of-lactobacillus-crispatus-by-an\|raw/691-biggs-2026-stabilization-of-lactobacillus-crispatus-by-an]] — **2성분 부형제 동결건조로 cold chain 독립 달성** (Biggs et al., *Sci. Transl. Med.* 2026, 18:eaea0984, DOI 10.1126/scitranslmed.aea0984, **원문 확인**): GRAS·식품첨가물·질내 소재 **479종 × 3농도 = 1,437개 제형** 고속 스크리닝 → trehalose 동등 이상 14종 → **제형 A(potassium gluconate + 염기성 아미노산계 LH)**. **60°C >2개월 생존 균 검출**(대조 trehalose 제형은 1주 후 검출 불가), Tg 상승·결정성 매트릭스·표면 노출 균체 최소화. **밀링 중 대조 대비 1.5-log 우위**, 습식조립 2.5-log vs 3.4-log 감소(p<0.0001). 캡슐·정제·oleogel·IVR 탑재(~2×10⁹ CFU/g), **양(ewe) 모델 1주 이상 검출**(무제형 48시간), 염증 없음; IVR은 5일 이후 급감·분비물 역충전·생물막. ⚠️ **ICH 안정성 시험 미수행**, 양은 *Lactobacillus* 비우점·pH ~6.7로 정착 평가 부적합, PG·LH 질내 투여 이력 없음, qPCR이라 생/사균 구분 불가, BV 임상 종결점 미평가. 🔴 **특허 출원 PCT/US2025/036107(*Lactobacillus*·*Bifidobacterium* 안정화 제형)**, 저자 다수 기업 이해관계 — Gates Foundation 지원

## 관련 wiki 링크

- [[Jay's Knowledge Base/wiki/next-generation-probiotics\|next-generation-probiotics]]
- [[Jay's Knowledge Base/wiki/akkermansia-muciniphila\|akkermansia-muciniphila]]
- [[Jay's Knowledge Base/wiki/lbp-regulatory-cmc\|lbp-regulatory-cmc]]
- [[Jay's Knowledge Base/wiki/short-chain-fatty-acids\|short-chain-fatty-acids]]
- [[Jay's Knowledge Base/wiki/microbiome-therapeutics\|microbiome-therapeutics]]
- [[Jay's Knowledge Base/wiki/probiotics-prebiotics-postbiotics\|probiotics-prebiotics-postbiotics]]

**추가 출처 (2026-10 정리)**:
- [[Jay's Knowledge Base/raw/636-li-2026-ultrasound-treated-akkermansia-muciniphila\|raw/636-li-2026-ultrasound-treated-akkermansia-muciniphila]] — *A. muciniphila* 포스트바이오틱의 **초음파 보조 열불활성화(U300W)** 공정이 대사체 조성을 바꾸고, 압출–구형화 + 부티릴화 전분 코팅으로 **대장 표적 펠릿**을 제조 (*Food Bioscience* 2026). 상세 [[Jay's Knowledge Base/wiki/probiotics-prebiotics-postbiotics\|probiotics-prebiotics-postbiotics]]
