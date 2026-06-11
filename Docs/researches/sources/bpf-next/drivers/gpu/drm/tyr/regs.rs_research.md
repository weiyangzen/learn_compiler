# Research: sources/bpf-next/drivers/gpu/drm/tyr/regs.rs

Source group: `group-001817-149085429c3c`
Grouped report: `Docs/researches/groups/group-001817-149085429c3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/tyr/regs.rs`
- Purpose: Rust MMIO register wrapper and Valhall register constants.
- Key symbols: generic `Register<const OFFSET>`, `read`/`write`, many `GPU_*`, `L2_*`, `MCU_*`, IRQ constants.
- Dependencies/integration: shared by probe/reset/power/info code.
- Risks/study notes: TODO notes missing 64-bit register abstraction; one constant (`L2_PWRTRANS_HI = 0x204`) is worth scrutiny when comparing against specs because nearby register block is otherwise monotonic.
