# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_vma_offset.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_vma_offset.c`
Task VMA iterator that counts unique TGIDs and computes file offset for a configured `address` within a target `pid`’s VMA range, printing `"OK"` when found. Integration role is validating offset math from `vm_start`/`vm_pgoff` and page-shift configuration.
