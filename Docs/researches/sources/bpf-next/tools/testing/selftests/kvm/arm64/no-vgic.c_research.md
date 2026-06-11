# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/no-vgic.c

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/no-vgic.c`
- Purpose: ensures that on GICv3/GICv5-capable systems, not configuring a virtual GIC causes the corresponding guest system registers/instructions to UNDEF and feature ID registers to advertise absence.
- Important symbols: `handled` flag, `check_sr_*` and `check_gicv5_*` macros, `guest_code_gicv3()`, `guest_code_gicv5()`, `guest_undef_handler()`, `test_guest_no_vgic()`.
- Dependencies/integration: uses `test_disable_default_vgic()` to suppress automatic VGIC setup, then probes ID registers and many ICC/GICv5 operations.
- Integration role: validates KVM’s runtime hiding of interrupt-controller features when userspace omits VGIC configuration.
- Risks: one exception is documented for `ICC_SRE_EL1`, which may be RAO/WI and non-trappable; the test treats it specially instead of forcing a trap.
- Study notes: the file checks both architectural advertisement and operational failure paths, which is stronger than just probing sysreg accesses.
