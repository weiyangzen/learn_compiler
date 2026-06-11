# Research: sources/bpf-next/arch/loongarch/kernel/kexec_efi.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/kexec_efi.c`
Purpose: `kexec_file_load` loader for EFI/PE-format LoongArch kernel images. Important symbols are `efi_kexec_probe`, `efi_kexec_load`, and exported ops table `kexec_efi_ops`; the loader validates the custom image header, allocates the kernel segment aligned to 2 MiB, and sets `image->start` to `kernel_entry` relative to load offset. Dependencies include `struct loongarch_image_header`, endian helpers, generic kexec buffer placement, and `load_other_segments()`. Integration role: file-based kexec entry for PE/EFI kernels, including initrd/cmdline segment negotiation. Risks/study notes: explicitly rejects zero `kernel_asize`; relocation support is effectively required, and the retry loop rewinds `image->nr_segments` when extra segments cannot fit.
