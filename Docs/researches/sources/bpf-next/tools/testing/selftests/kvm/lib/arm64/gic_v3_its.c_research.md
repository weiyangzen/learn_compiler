# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/gic_v3_its.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/gic_v3_its.c`
- Purpose: guest-side ITS helper library for programming BASER tables, command queue state, and common ITS commands used in interrupt translation tests.
- Key symbols: low-level MMIO helpers (`its_read_u64()`, `its_write_u64()`), table installers (`its_install_table()`, `its_install_cmdq()`), command encoding helpers, `its_send_cmd()`, and higher-level builders like `its_send_mapd_cmd()`, `its_send_mapc_cmd()`, `its_send_mapti_cmd()`, `its_send_invall_cmd()`, `its_send_sync_cmd()`.
- Dependencies/integration: depends on `GITS_*` register definitions, guest-visible ITS mapping from host-side vGIC/ITS setup, and ARM memory barriers (`dsb(ishst)`). It assumes KVM processes the ITS command queue synchronously after `CWRITER` updates.
- Risks/study notes: command encoding is binary-protocol-sensitive and endian-corrected via `its_fixup_cmd()`. `GITS_CMDQ_POLL_ITERATIONS` is `0`, so asynchronous implementations would trip assertions if behavior changes.
