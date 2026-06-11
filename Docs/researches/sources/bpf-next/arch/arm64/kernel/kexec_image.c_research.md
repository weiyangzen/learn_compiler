# Research: sources/bpf-next/arch/arm64/kernel/kexec_image.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/kexec_image.c`
Purpose: `kexec_file` loader for raw arm64 `Image` kernels. Important symbols are `image_probe()`, `image_load()`, and exported ops table `kexec_image_ops`. Dependencies include the arm64 `Image` header ABI, CPU feature/granule checks, `kexec_add_buffer()`, and `load_other_segments()` from `machine_kexec_file.c`. Integration role: it validates the bootable image, chooses a physical placement satisfying alignment and segment constraints, and sets the entry/start address. Risks are header ABI strictness (`image_size` must be non-zero), feature mismatch rejection, and iterative placement failures when initrd/DTB cannot fit around chosen kernel placement. Study notes: `text_offset` is applied after allocation, so segment memory vs entry address differs.
