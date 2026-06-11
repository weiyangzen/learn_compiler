# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_5_pmfw.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_5_pmfw.h`
- Purpose: PMFW feature map and scratch status for SMU v13.0.5.
- Important symbols/config: includes `smu13_driver_if_v13_0_5.h`; 50 feature bits with strong emphasis on deep-sleep, PCC, GMI/XGMI, VDDOFF, GFXOFF; `FwStatus_t` reports current/target clock levels plus ULV/S0i2/whisper/GfxOn and feature-status bitmap.
- Dependencies: explicit include of the corresponding driver-if header.
- Integration role: status decoder for an interface that looks more clock-domain-centric than the APU PMFW headers.
- Risks: `FeatureStatus[NUM_FEATURES / 32]` uses integer division, yielding one 32-bit word for 50 features only if the intent is partial coverage; if consumers expected two words, this would be a trap. The file itself does not clarify.
- Study notes: unlike other PMFW scratch structs, this one mixes DPM levels with a feature bitmap and a SMN register address field, suggesting more debug/service use.
