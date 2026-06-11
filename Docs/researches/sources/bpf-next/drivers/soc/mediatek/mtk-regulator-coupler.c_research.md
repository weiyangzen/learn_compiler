# Research: sources/bpf-next/drivers/soc/mediatek/mtk-regulator-coupler.c

Source group: `group-003289-147066e38e74`
Grouped report: `Docs/researches/groups/group-003289-147066e38e74_research.md`

## `sources/bpf-next/drivers/soc/mediatek/mtk-regulator-coupler.c`
Purpose: MediaTek-specific regulator coupler for GPU/VSRAM voltage pairing.

Important symbols/config:
- `struct mediatek_regulator_coupler` stores the coupler object and the detected VSRAM regulator.
- `mediatek_regulator_balance_voltage()` only supports 2-regulator couples and only actively manages the non-SRAM rail, pushing VSRAM first within spread/constraint limits.
- Attach logic keys off regulator names containing `"sram"` and `"vgpu"`/`"Vgpu"`.

Dependencies/integration:
- Uses regulator core coupler APIs and is registered at `arch_initcall()` only on selected compatible machines (`mt8183`, `mt8186`, `mt8188`, `mt8192`).
- Intended to supplement generic regulator balancing with SoC-specific coupling semantics.

Risks/study notes:
- Name-based detection is brittle; unexpected regulator naming bypasses the custom coupler.
- Direct balancing of the SRAM rail is rejected once it is in active use (`-EPERM`), so callers must drive the GPU rail and let coupling propagate.
