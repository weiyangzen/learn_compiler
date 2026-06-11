# Research: sources/bpf-next/arch/riscv/kernel/vec-copy-unaligned.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vec-copy-unaligned.S`
Vectorized misaligned-copy helpers used by unaligned access benchmarking: `__riscv_copy_vec_words_unaligned` and `__riscv_copy_vec_bytes_unaligned`. They use `zve32x` vector loads/stores over fixed chunk sizes without pre-aligning buffers.

Integration role is performance measurement support in `unaligned_access_speed.c`, not general memcpy replacement. Risk is limited to benchmark fidelity; the functions explicitly truncate sizes to a word or 8-byte multiple.
