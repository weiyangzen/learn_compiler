# Research: sources/bpf-next/sound/pci/asihpi/hpidspcd.h

Source group: `group-004236-d38fb8495526`
Grouped report: `Docs/researches/groups/group-004236-d38fb8495526_research.md`

## `sources/bpf-next/sound/pci/asihpi/hpidspcd.h`
- Purpose: public declarations for the DSP firmware reader and firmware header ABI.
- Important symbols/configuration: `struct code_header` is fixed at 20 bytes and contains size, `"CODE"` type, adapter ID, firmware version, and checksum. `struct dsp_code` tracks header, total word length, read cursor, and private loader state.
- Dependencies/integration: included by bootloader backends; `compile_time_assert` enforces header size, which must also match the external DSP binary generator mentioned in comments.
- Risks/study notes: checksum exists in the header but no verification is visible here. Header layout is effectively an on-disk ABI; changes would break both firmware generation and runtime loading.
