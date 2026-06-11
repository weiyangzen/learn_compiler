# Research: sources/bpf-next/drivers/platform/x86/dell/dell-smbios-smm.c

Source group: `group-003082-64e21d017497`
Grouped report: `Docs/researches/groups/group-003082-64e21d017497_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/dell-smbios-smm.c`
- Purpose: SMM/SMI backend for the Dell SMBIOS abstraction using `dcdbas`.
- Important symbols:
  - `parse_da_table()` extracts `cmdIOAddress` and `cmdIOCode` from DMI type `0xda`.
  - `dell_smbios_smm_call()` copies a `calling_interface_buffer` into a DMA buffer and triggers `dcdbas_smi_request()`.
  - `test_wsmt_enabled()` probes whether WSMT protection blocks SMM access and disables this backend if so.
- Dependencies/config: `dcdbas` exported APIs, DMI, platform device, shared SMBIOS header.
- Integration role:
  - Registers itself with `dell-smbios-base` at priority `0`, making it a lower-priority fallback behind the WMI backend.
- Risks:
  - Ignores the return code of `dcdbas_smi_request()` inside `dell_smbios_smm_call()`.
  - WSMT detection is heuristic: it writes a dummy return value and infers failure if firmware leaves it unchanged.
  - Buffer size is fixed to one page.
- Study notes: this file is intentionally minimal because policy lives in `dell-smbios-base.c` and transport primitives live in `dcdbas.c`.
