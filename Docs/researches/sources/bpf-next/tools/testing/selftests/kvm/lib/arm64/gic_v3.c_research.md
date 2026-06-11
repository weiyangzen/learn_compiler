# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/gic_v3.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/gic_v3.c`
- Purpose: guest-side ARM GICv3 implementation, covering distributor/redistributor init, interrupt register access, system-register CPU interface operations, and LPI redistributor enablement.
- Key symbols/config: `struct gicv3_data`, `GICV3_MAX_CPUS`, `DIST_BIT`, `get_intid_range()`, `gicv3_access_reg()`, `gicv3_cpu_init()`, `gicv3_dist_init()`, `gicv3_init()`, and exported `gicv3_ops`. Register wait helpers (`*_wait_for_rwp`) protect against programming races.
- Dependencies/integration: uses memory-mapped `GICD_*` / `GICR_*` regions and system registers (`ICC_*`) exposed by the VM/vGIC setup code. `gic.c` selects this backend; tests can also call `gic_rdist_enable_lpis()` for ITS/LPI scenarios.
- Risks/study notes: register addressing logic is subtle because SGIs/PPIs use per-CPU redistributors while SPIs use the distributor. Several assumptions are enforced by `GUEST_ASSERT`, notably CPU numbering in `GICR_TYPER`, valid INTID ranges, and bounded SPI count.
