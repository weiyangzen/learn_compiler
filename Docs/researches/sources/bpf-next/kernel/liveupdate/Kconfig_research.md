# Research: sources/bpf-next/kernel/liveupdate/Kconfig

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/liveupdate/Kconfig`
- Purpose/integration: config surface for new Kexec Handover (`KEXEC_HANDOVER*`) and Live Update Orchestrator (`LIVEUPDATE*`) subsystems.
- Key symbols/deps: `KEXEC_HANDOVER` selects `MEMBLOCK_KHO_SCRATCH`, `KEXEC_FILE`, `LIBFDT`, `CMA`; `LIVEUPDATE` depends on `KEXEC_HANDOVER`; `LIVEUPDATE_MEMFD` layers memfd preservation support; debug/debugfs toggles gate observability and overlap checks.
- Risks/study notes: feature tree is explicitly kexec-based, not classic livepatch. `KEXEC_HANDOVER_ENABLE_DEFAULT` changes boot-time default via `kho=on/off`, which matters for behavior before userspace.
