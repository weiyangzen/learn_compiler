# Research: sources/bpf-next/include/acpi/pcc.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/pcc.h`
- Purpose: ACPI PCC mailbox abstraction shared by consumers like CPPC, exposing channel metadata and subspace request/free APIs.
- Important symbols: `struct pcc_mbox_chan`, PCC shared-memory signature/status/command flags, `MAX_PCC_SUBSPACES`, and `pcc_mbox_request_channel()/pcc_mbox_free_channel()`.
- Dependencies/integration: depends on Linux mailbox framework and is enabled by `CONFIG_PCC`; users get either a real channel descriptor or an `ERR_PTR(-ENODEV)` stub.
- Risks/study notes: shared-memory fields mirror PCCT/PCC firmware layouts, so mailbox users must synchronize command/status bits correctly. The split between transport (`mbox_chan`) and ACPI shared-memory metadata is the main design idea.
