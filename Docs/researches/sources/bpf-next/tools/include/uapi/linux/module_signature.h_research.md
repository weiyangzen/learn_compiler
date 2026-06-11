# Research: sources/bpf-next/tools/include/uapi/linux/module_signature.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/module_signature.h`
Purpose: ABI definitions for appended kernel module signatures. Important symbols are `MODULE_SIGNATURE_MARKER`, `enum module_signature_type`, and `struct module_signature`; dependency is `linux/types.h`. Integration role: this describes the trailer metadata block after signer/key/signature payloads for signed modules. Risks/study notes: `sig_len` is big-endian (`__be32`), and the file only describes the wrapper/trailer, not the crypto algorithm tables or PKCS#7 payload format itself.
