# Research: sources/bpf-next/tools/perf/util/bpf-utils.c

Source group: `group-004546-f1285e6392cc`
Grouped report: `Docs/researches/groups/group-004546-f1285e6392cc_research.md`

## `sources/bpf-next/tools/perf/util/bpf-utils.c`
- Purpose: fetches selected variable-length arrays from `bpf_prog_info` into one contiguous `perf_bpil` allocation and converts between absolute pointers and file-storable offsets.
- Important symbols: `bpil_array_desc[]` describes each fetchable `bpf_prog_info` array; `get_bpf_prog_info_linear()` performs the two-pass size/query/fill/verify flow; `bpil_addr_to_offs()` and `bpil_offs_to_addr()` translate array pointers for serialization.
- Dependencies: depends on libbpf `bpf_obj_get_info_by_fd()`, kernel `bpf_prog_info` layout, and perf debug/warning helpers.
- Integration role: this utility underpins BPF event synthesis/storage by turning kernel-owned scattered metadata into a stable self-contained blob.
- Risks: correctness assumes kernel-reported counts/sizes remain stable across the two info queries; the code validates that and fails on mismatch, which is good defensive behavior.
- Study notes: this file is mostly ABI marshaling. The key concept is that the `perf_bpil` blob is designed to be written to disk and later reconstructed by converting stored offsets back to addresses.
