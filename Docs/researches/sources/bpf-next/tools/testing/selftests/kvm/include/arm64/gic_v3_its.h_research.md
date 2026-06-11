# Research: sources/bpf-next/tools/testing/selftests/kvm/include/arm64/gic_v3_its.h

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/arm64/gic_v3_its.h`
Purpose: public prototype header for guest-side ITS setup and command emission helpers. Important symbols: `its_init()`, `its_send_mapd_cmd()`, `its_send_mapc_cmd()`, `its_send_mapti_cmd()`, `its_send_invall_cmd()`, `its_send_sync_cmd()`. Dependencies/integration: consumed by LPI/ITS tests and paired with the register definitions in `gic_v3.h`. Risks/study notes: no implementation is shown here, so queue format and synchronization details must be studied elsewhere if behavior needs deeper analysis.
