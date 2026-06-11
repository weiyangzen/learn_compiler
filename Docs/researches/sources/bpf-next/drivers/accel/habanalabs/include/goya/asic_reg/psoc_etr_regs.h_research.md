# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_etr_regs.h

Source group: `group-001010-e0392abb0b4a`
Grouped report: `Docs/researches/groups/group-001010-e0392abb0b4a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_etr_regs.h`
- Auto-generated register offsets for `PSOC_ETR`, which matches an embedded trace router/trace sink style block.
- Important groups: ring/buffer pointers and sizing (`RSZ`, `RRD`, `RRP`, `RWP`, `RWD`), trigger/control/mode/watermark registers, AXI/base-address controls, formatter/flush control (`FFSR`, `FFCR`, `PSCR`), integration test registers (`IT*`), claim/lock/authentication registers, and standard component/peripheral ID registers.
- Integration role: likely used for trace capture or debug data extraction in the PSOC domain. Risks are that this header gives only addresses, and many registers are diagnostic or security-sensitive (`LAR`, `AUTHSTATUS`). Study notes: the presence of CoreSight-style ID/auth registers is the strongest clue to treat this as debug infrastructure rather than normal runtime control.
