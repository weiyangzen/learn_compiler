# Research: sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu-keyctl.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu-keyctl.c`
- Purpose: integrates MCU-backed ECDSA signing into the Linux keyctl asymmetric key API.
- Important symbols: `omnia_mcu_sign()` sends `OMNIA_CMD_CRYPTO_SIGN_MESSAGE` with a SHA-256 digest and waits for completion signaled by `OMNIA_INT_MESSAGE_SIGNED`; `omnia_msg_signed_irq_handler()` collects the signature; `omnia_signing_key_subtype` defines key metadata and callbacks.
- Dependencies/config: key subsystem, completions, signing-key helper API, MCU IRQ request helper.
- Integration role: feature module layered on top of the generic `.turris-signing-keys` key type from `turris-signing-key.c`.
- Risks: only one signing operation may be active (`sign_requested` guard); interruption during wait returns `-EINTR`; the code assumes the caller passes exactly a SHA-256 digest, not arbitrary message bytes.
- Study notes: public key is read once at registration and later exposed/read through the helper key type.
