# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_bpf_ma.c

Source group: `group-004587-11f473f662c2`
Grouped report: `Docs/researches/groups/group-004587-11f473f662c2_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_bpf_ma.c`
- Purpose: exercises BPF memory allocator behavior through several named subprograms selected from one skeleton.
- Important symbols: `do_bpf_ma_test(name)` opens skeleton, queries BTF for struct IDs named `bin_data_%u` and `percpu_bin_data_%u`, writes those IDs into rodata arrays, enables one target program by name, then loads/attaches and checks `skel->bss->err`.
- Dependencies: `test_bpf_ma.skel.h`, `bpf/btf.h`, `bpf_object__btf()`, `btf__find_by_name_kind()`.
- Integration role: user-space setup glue for allocator tests that depend on dynamically discovering BTF IDs and passing them into BPF via rodata before load.
- Risks: tightly coupled to exact BTF type names generated in the object; failure modes can come from BTF layout mismatches rather than allocator logic.
- Study notes: the notable pattern is runtime BTF ID resolution feeding rodata before load, which is more interesting here than the sleep-based trigger itself.
