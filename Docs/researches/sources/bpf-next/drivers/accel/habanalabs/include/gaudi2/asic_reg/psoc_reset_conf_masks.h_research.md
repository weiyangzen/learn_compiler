# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_reset_conf_masks.h

Source group: `group-001006-3617432cca70`
Grouped report: `Docs/researches/groups/group-001006-3617432cca70_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_reset_conf_masks.h`
Purpose: auto-generated bitfield metadata for the `PSOC_RESET_CONF` block. It describes how reset-control registers are packed, not where they live.

Important symbols/configuration: nearly every register exposes `*_SHIFT` and `*_MASK` pairs. The file is organized by reset cause (`PRSTN`, `SOFT`, `FW`, `WD`, `MNL`, `FLR`, `ECC_DERR`, `SW`) and by unit (`PSOC`, `CPU`, `ARC`, `SIF`, `TPC`, `NIC`, etc.). Mask widths encode unit fanout: single-bit units like `PSOC`/`CPU`/`PMMU`, wider masks for replicated engines like `TPC` (`0x1FFFFFF`), `NIC` (`0xFFF`), `VIDEO_DEC` (`0x3FF`), `PLL_L` (`0xFFFFFFFF`). `*_CLK_RST_CTRL` entries consistently expose `RST_SEL` in bits `0..7` and `CLK_DIS` at bit `16`.

Dependencies: meant to pair with `psoc_reset_conf_regs.h`; consumers need both the register address macros and these field masks. It also implicitly aligns with topology constants in `gaudi2.h` (engine counts).

Integration role: this is the low-level ABI for Gaudi2 reset sequencing, clock gating during reset, and unit-level reset broadcast. Driver code can compose writes without hardcoding bit widths.

Risks: auto-generated headers are easy to misuse if software assumes all reset enables are 1-bit; many are multi-bit vectors. Any generator/register-spec drift would silently corrupt reset targeting. Manual edits are explicitly forbidden.

Study notes: read this as a reset matrix. First block answers “which reset cause affects which units”; later `*_UNIT_RST` entries look like direct per-unit reset controls; final `*_CLK_RST_CTRL` entries are per-instance reset/clock selectors.
