# Research: sources/bpf-next/include/linux/tpm_eventlog.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/tpm_eventlog.h`
- Purpose: defines TPM/TCG event log record formats and includes an inline parser for TPM2 event sizes.
- Important symbols/configuration: event structs for TCPA/EFI/TCG formats (`tcpa_event`, `tcg_pcr_event`, `tcg_pcr_event2_head`, `tcg_efi_specid_event_head`); `__calc_tpm2_event_size()` walks digest lists using the Spec ID header’s algorithm table.
- Dependencies: includes `linux/tpm.h`; optional endianness handling via `CONFIG_PPC64`; optional platform remap hooks via `TPM_MEMREMAP`/`TPM_MEMUNMAP`.
- Integration role: lets firmware log readers validate and step through variable-length TPM2 entries without hardcoding digest sizes.
- Risks: parser handles potentially malformed byte streams and must avoid over-trusting header content; `memcmp(..., sizeof(TCG_SPECID_SIG))` includes the trailing NUL from the macro literal, so callers must provide exact in-memory layout; mapping/unmapping logic depends on correct platform overrides.
- Study notes: the first event is treated as mandatory Spec ID metadata; unrecognized digest algorithms make the whole event unparseable and return size 0.
