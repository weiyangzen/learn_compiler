# Research: sources/bpf-next/net/netlabel/netlabel_unlabeled.h

Source group: `group-004117-5f127be64d0f`
Grouped report: `Docs/researches/groups/group-004117-5f127be64d0f_research.md`

## `sources/bpf-next/net/netlabel/netlabel_unlabeled.h`
- Purpose: header for the unlabeled Generic Netlink ABI and internal unlabeled-hash APIs.
- Important symbols: command enums `NLBL_UNLABEL_C_*`, attribute enums `NLBL_UNLABEL_A_*`, `NETLBL_UNLHSH_BITSIZE`, `netlbl_unlabel_init()`, `netlbl_unlhsh_add/remove()`, `netlbl_unlabel_getattr()`, `netlbl_unlabel_defconf()`.
- Dependencies: `net/netlabel.h`.
- Integration role: common contract for the unlabeled admin plane and fallback-label runtime path.
- Risks: the ABI uses raw binary security context blobs in `NLBL_UNLABEL_A_SECCTX`; correctness depends on LSM conversions in the `.c` file.
- Study notes: this subsystem is about incoming unlabeled traffic, not outgoing domain-to-protocol selection.
