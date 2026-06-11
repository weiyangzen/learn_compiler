# Research: sources/bpf-next/arch/s390/kernel/kexec_image.c

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/kexec_image.c`
Purpose: raw-image loader for `kexec_file_load` when the kernel image is not parsed as ELF.

Important symbols/configuration: `kexec_file_add_kernel_image()` maps the whole kernel blob at address 0 or crashkernel base, sets `data.parm = image->kernel_buf + PARMAREA`, and marks the IPL report component signed/verified; `s390_image_probe()` always returns success.

Dependencies: generic `kexec_add_buffer`, `ipl_report_add_component`, shared component builder in `machine_kexec_file.c`.

Integration role: fallback loader in `kexec_file_loaders[]`; lets users load opaque images that the ELF backend rejects.

Risks: probe accepts anything, so backend selection ordering matters; correctness depends on the image already containing a usable lowcore/parm layout.

Study notes: this is intentionally permissive compared with the ELF loader.
