# Research: sources/bpf-next/drivers/firmware/google/vpd_decode.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/google/vpd_decode.c`
Purpose: decode the compact Google VPD string format. Important symbols are `vpd_decode_len()`, `vpd_decode_entry()`, and exported `vpd_decode_string()`. Dependencies: only the local VPD format header. Integration role: parser used by `vpd.c` to walk encoded key/value pairs. Risks/study notes: length decoding is variable-length and fully bounds-checked; only `VPD_TYPE_STRING` triggers callbacks, while `VPD_TYPE_INFO` entries are parsed then ignored.
