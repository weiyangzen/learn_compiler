# Research: sources/bpf-next/security/integrity/ima/ima_template_lib.h

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/integrity/ima/ima_template_lib.h`
- Purpose: public header for IMA template-field helpers.
- Important symbols: exposes display helpers, `ima_parse_buf()`, and the per-field `*_init()` constructors for digests, names, signatures, inode DAC/mode, and inode xattr lists; defines `ENFORCE_FIELDS` and `ENFORCE_BUFEND` parse checks.
- Dependencies/config: includes `linux/seq_file.h` and local `ima.h`, so exported APIs are tied to kernel seq-file output and IMA internal field/event structs.
- Integration role: stable internal contract used by other IMA template code to construct and emit measurement records.
- Risks/study notes: API is broad but intentionally thin; semantics like “return 0 when a field is intentionally omitted” are not encoded in the prototypes, so call sites must know per-helper behavior.
