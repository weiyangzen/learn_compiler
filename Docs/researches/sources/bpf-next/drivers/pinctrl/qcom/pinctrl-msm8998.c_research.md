# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8998.c

Source group: `group-003029-0926ad7f34a0`
Grouped report: `Docs/researches/groups/group-003029-0926ad7f34a0_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8998.c`
- Purpose: `msm8998` TLMM description, structurally similar to `msm8996` but split across hardware regions and with an extra dedicated `UFS_RESET` pin block.
- Important symbols/config: base regions `NORTH 0x500000`, `WEST 0x100000`, `EAST 0x900000`; `PINGROUP(id, base, ...)` computes per-pin register addresses from the selected tile base; `SDC_QDSD_PINGROUP()` handles SDC2 fixed pins; `UFS_RESET()` defines a non-GPIO pad with its own control/data registers.
- Data model: `msm8998_pins` covers GPIO `0..149`, SDC2 pins `150..152`, and `UFS_RESET` `153`. `enum msm8998_functions`, `msm8998_functions[]`, and `msm8998_groups[]` define mux IDs and per-pin alternatives; many groups use `_` placeholders to preserve mux slot positions.
- Dependencies/integration: uses the same `pinctrl-msm.h` core and binds to `qcom,msm8998-pinctrl`. `msm8998_pinctrl` passes pin/function/group counts and wakeirq data to `msm_pinctrl_probe()`.
- Wake/ABI relevance: `msm8998_mpm_map[]` defines wake-capable GPIO routing; region base constants and fixed offsets for SDC/UFS are ABI-relevant to the driver’s MMIO programming.
- Risks/study notes: three register regions make pin-location mistakes easier than on single-base SoCs. There is extensive aliasing between serial, audio, debug, and display functions, so the `*_groups[]` arrays are the quickest way to answer “where can function X live?” while `msm8998_groups[]` answers “what else conflicts on that pin?”
