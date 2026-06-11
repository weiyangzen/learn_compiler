# Research: sources/bpf-next/drivers/scsi/bfa/bfa_fc.h

Source group: `group-003182-bbbc424da1df`
Grouped report: `Docs/researches/groups/group-003182-bbbc424da1df_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_fc.h`
- Purpose: Fibre Channel protocol definition header covering on-wire frame headers, ELS/BLS payloads, CT/Name Server/FDMI payloads, FCP command/response formats, RNID/RPSC structures, symbolic-name/alpa helpers, and protocol constants.
- Important symbols/config: `struct fchs_s` is the core FC frame header; large sets of enums define ELS commands, CT opcodes, reason codes, classes of service, port speeds, and timeout defaults; structures such as `fc_logi_s`, `fc_prli_s`, `fc_adisc_s`, `fc_rrq_s`, `fcp_cmnd_s`, `fcp_resp_s`, and CT/FDMI request types are the wire-format building blocks.
- Dependencies: only depends on `bfad_drv.h` for base integer/kernel types.
- Integration role: this is the protocol ABI consumed by `bfa_fcbuild.c` and likely by login/discovery/exchange-management code elsewhere in the driver.
- Risks: extensive packed bitfields are endian-sensitive and must match FC specs exactly; many fields are 24-bit logical values encoded inside host words; duplicated RNID associated-type defines appear in the file and can confuse maintenance.
- Study notes: use this as a reference, not a narrative. For understanding behavior in this subset, prioritize `fchs_s`, ELS login/authentication structs, FCP command/response structs, and CT name-server request structs.
