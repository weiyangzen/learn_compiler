# Research: sources/bpf-next/drivers/platform/x86/amd/pmf/pmf.h

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/pmf/pmf.h`
- Purpose: central PMF internal header defining ACPI function IDs, SMU command IDs, metrics structures, policy/TA structs, and device state.
- Key symbols/config: `struct amd_pmf_dev` aggregates locks, buffers, work items, ACPI request snapshots, platform-profile state, TEE state, and Smart PC ring buffer; large packed structs model ACPI/firmware payloads such as `apmf_*`, `smu_pmf_metrics*`, and TA shared memory.
- Dependencies/integration: shared across PMF core, ACPI glue, Auto Mode, CnQF, and Smart PC layers.
- Risks/study notes: many structs are firmware/TA ABI surfaces and must remain layout-stable; this header also reveals unsupported/hidden parts of the PMF stack (`sps`, `tee-if`) that are referenced but not visible here.
