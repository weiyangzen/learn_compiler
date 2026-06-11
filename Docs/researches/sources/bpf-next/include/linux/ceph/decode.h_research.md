# Research: sources/bpf-next/include/linux/ceph/decode.h

Source group: `group-003748-f9c6bba53dea`
Grouped report: `Docs/researches/groups/group-003748-f9c6bba53dea_research.md`

## `sources/bpf-next/include/linux/ceph/decode.h`
Purpose: core safe/unsafe Ceph wire-format decode/encode helpers for integers, strings, timespecs, addresses, and versioned encoding blocks. Key pieces are `ceph_decode_*`, `ceph_encode_*`, `ceph_has_room`, `ceph_extract_encoded_string`, `ceph_start_encoding`, `ceph_start_decoding`, and banner-address conversion helpers; this header is foundational to all Ceph protocol parsing, with risks around pointer arithmetic, end-bound checking, allocation failure paths, and 2106 overflow noted in `ceph_decode_timespec64`.
