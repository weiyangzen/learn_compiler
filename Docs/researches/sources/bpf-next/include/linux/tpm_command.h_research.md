# Research: sources/bpf-next/include/linux/tpm_command.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/tpm_command.h`
- Purpose: legacy TPM 1.2 command/tag constants used by older TPM command builders.
- Important symbols/configuration: request/response tags (`TPM_TAG_*`), ordinals for `GETRANDOM`, auth sessions (`OSAP`, `OIAP`), and sealing commands; `SRKHANDLE` and `TPM_NONCE_SIZE`.
- Dependencies: none beyond standard preprocessing; this is a pure constant header.
- Integration role: complements `tpm.h` for TPM 1.2 paths where commands are identified by ordinal rather than TPM2 command codes.
- Risks: values are bare integers, not typed enums; easy to mix with TPM2 constants if call sites are not clearly version-gated.
- Study notes: treat this as a spec mirror for old code, not a new abstraction layer.
