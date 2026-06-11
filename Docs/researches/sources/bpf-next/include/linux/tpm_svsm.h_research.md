# Research: sources/bpf-next/include/linux/tpm_svsm.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/tpm_svsm.h`
- Purpose: helper types and inline marshal/unmarshal logic for AMD SVSM vTPM hypercall protocol.
- Important symbols/configuration: fixed buffer cap `SVSM_VTPM_MAX_BUFFER`; request/response structs for generic and `TPM_SEND_COMMAND` traffic; `svsm_vtpm_cmd_request_fill()` and `svsm_vtpm_cmd_response_parse()`.
- Dependencies: errno/string/types only; no TPM core dependency here.
- Integration role: small transport shim for guests speaking the AMD SVSM-defined vTPM protocol, likely below normal TPM command submission.
- Risks: structs are wire-format-sensitive and `svsm_vtpm_cmd_request` is `__packed`; inline code writes raw little-endian/native `u32` fields without explicit conversion, so protocol endianness assumptions are baked in; response parser trusts `resp->buf_size` enough to compare against max before copying.
- Study notes: command number `8` is hardcoded as `TPM_SEND_COMMAND`; size checks are the main safety feature in this header.
