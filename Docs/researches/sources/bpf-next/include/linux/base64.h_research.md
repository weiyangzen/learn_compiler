# Research: sources/bpf-next/include/linux/base64.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/base64.h`
- Purpose: small kernel base64 encode/decode API with variant selection.
- Important symbols: `enum base64_variant` supports standard RFC 4648, URL-safe RFC 4648, and IMAP RFC 3501 alphabets; `BASE64_CHARS(nbytes)` estimates encoded length; `base64_encode`/`base64_decode` accept a `padding` flag.
- Dependencies: only `linux/types.h`; implementation is elsewhere.
- Integration role: shared utility for kernel subsystems that need textual binary encoding with selectable alphabet/padding behavior.
- Risks: callers must size buffers correctly and keep encode/decode variant and padding settings consistent; the length macro rounds for encoded size but does not include a trailing NUL.
- Study notes: notable because it generalizes the earlier single-alphabet helper into variant-aware APIs.
