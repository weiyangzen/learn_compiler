# Research: sources/bpf-next/drivers/platform/x86/dell/dcdbas.h

Source group: `group-003082-64e21d017497`
Grouped report: `Docs/researches/groups/group-003082-64e21d017497_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/dcdbas.h`
- Purpose: shared constants, packed firmware ABI structs, and helper prototypes for `dcdbas`.
- Important symbols:
  - Limits and control flags: `MAX_SMI_DATA_BUF_SIZE`, `HC_ACTION_*`, `HC_SMITYPE_*`, timeout constants.
  - Packed firmware payloads: `struct smi_cmd`, `struct apm_cmd`, `struct smm_eps_table`, `struct smi_buffer`.
  - Sysfs attr macros `DCDBAS_DEV_ATTR_RW/RO/WO`.
- Dependencies/config: low-level types and sysfs/device headers.
- Integration role: consumed by `dcdbas.c` and `dell-smbios-smm.c` to speak the SMI/SMM firmware ABI.
- Risks:
  - Struct packing and field sizes are ABI-critical; any change would break firmware interoperability.
  - `command_buffer[1]` is a classic flexible tail placeholder and must be handled with care.
- Study notes: this header captures the real firmware contract more clearly than the implementation file comments.
