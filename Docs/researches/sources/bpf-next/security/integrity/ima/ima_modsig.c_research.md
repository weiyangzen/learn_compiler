# Research: sources/bpf-next/security/integrity/ima/ima_modsig.c

Source group: `group-004195-fc0b389122d2`
Grouped report: `Docs/researches/groups/group-004195-fc0b389122d2_research.md`

## `sources/bpf-next/security/integrity/ima/ima_modsig.c`
- Adds support for module-style appended signatures as an appraisal source and measurement template field source.
- `struct modsig` stores parsed PKCS#7 state, detached-data digest metadata, and raw PKCS#7 bytes for template emission.
- `ima_read_modsig()` locates `MODULE_SIGNATURE_MARKER`, validates the trailer with `mod_check_sig()`, parses PKCS#7, and captures raw signature bytes. `ima_collect_modsig()` computes the digest over the file content excluding the appended signature.
- Integration role: appraisal paths can accept `appraise_type=imasig|modsig`; template logic can include `d-modsig` and `modsig` fields; blacklist checking can use the modsig digest.
- Risks/study notes: ordinary IMA file hashes include the appended signature, so modsig verification intentionally requires a separate digest path; templates with `modsig` but without `d-modsig` are warned about elsewhere because validation becomes incomplete.
