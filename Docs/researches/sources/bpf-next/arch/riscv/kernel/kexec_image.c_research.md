# Research: sources/bpf-next/arch/riscv/kernel/kexec_image.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/kexec_image.c`
- Purpose: kexec_file loader for raw RISC-V `Image` format.
- Important symbols: `image_probe()`, `image_load()`, `image_kexec_ops`.
- Dependencies: `struct riscv_image_header`, endianness helpers, `kexec_add_buffer()`, `load_extra_segments()`.
- Integration role: simpler alternative to ELF loader when the kernel is packaged as a bootable `Image`.
- Risks: header validation is intentionally minimal here: checks size, `magic2` for newer header versions, endianness, and `image_size`.
- Study notes: alignment uses the image header’s `text_offset`, matching boot protocol placement expectations.
