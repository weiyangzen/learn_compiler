# Research: sources/bpf-next/drivers/gpu/drm/radeon/r600_reg.h

Source group: `group-001784-686a516b6310`
Grouped report: `Docs/researches/groups/group-001784-686a516b6310_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/r600_reg.h`
Purpose: low-level MMIO register and bitfield definitions for R600/R700 blocks, including PCIe/RCU/UVD access ports, memory controller VM/aperture registers, power management controls, audio registers, and HDMI instance offsets.

Important symbols/configuration:
- Memory/VM register families: `R600_MC_VM_*`, `R700_MC_VM_*`, `R600_RAMCFG`, `R600_CITF_CNTL`, `R700_MC_CITF_CNTL`.
- Power/clocking-related registers and bits: `R600_GENERAL_PWRMGT`, GPIO/VID control registers, `R600_CG_SPLL_FUNC_CNTL`, `R600_CG_SPLL_STATUS`.
- Display pixel format/crossbar control: `R600_D1GRPH_SWAP_CONTROL` and its field encoders.
- Audio register block: `R600_AUDIO_*` definitions, explicitly noted as reverse-engineered.
- HDMI per-instance offsets: `DCE2_HDMI_OFFSET0/1`, `DCE3_HDMI_OFFSET0/1`.

Dependencies/integration:
- This header is pure binary-tooling/ABI surface: other driver files use these constants to form MMIO reads/writes and packet field programming.
- It complements `r600d.h`; together they provide raw hardware vocabulary for the R600 driver.

Risks:
- The comment that audio registers were reverse engineered means semantic accuracy may be imperfect even if the offsets work in practice.
- Mixed R600/R700 register variants require correct family gating by callers; the header itself provides no safety.

Study notes:
- This file is best read as a register map, not logic.
- When a C file writes a “magic” register, this header is where to recover the block name, offset, and bit meanings.
