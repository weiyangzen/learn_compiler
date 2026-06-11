# Research: sources/bpf-next/tools/lib/bpf/strset.c

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/bpf/strset.c`
- Purpose: deduplicated string-table builder backed by contiguous string storage plus a hashmap keyed by string offsets.
- Important symbols: `struct strset`, `strset__new/free/data/data_size/find_str/add_str`, plus internal hash/equality callbacks over offsets into `strs_data`.
- Dependencies: `hashmap` API and `libbpf_add_mem()` growth helper from `libbpf_internal.h`.
- Integration role: useful for assembling compact string blobs where stable offsets matter, while avoiding duplicate inserts.
- Risks/study notes: lookup/add work by temporarily appending the probed string into backing storage before hashmap operations; correctness depends on not incrementing `strs_data_len` until uniqueness is confirmed; initial data may contain duplicates and they are tolerated.
