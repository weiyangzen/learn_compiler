# Research: sources/bpf-next/arch/x86/boot/Makefile

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/Makefile`
- Purpose: build logic for the 16-bit/real-mode boot stub, setup binary, compressed kernel wrapper, and legacy image formats (`fdimage`, `hdimage`, `isoimage`).
- Important symbols/configuration: `setup-y` object list, `SVGA_MODE`, `mkcpustr`, `zoffset.h`, `setup.elf`, `setup.bin`, `bzImage`; `CONFIG_X86_APM_BOOT` adds `apm.o`.
- Dependencies/integration: consumes `REALMODE_CFLAGS` from parent arch Makefile, builds `compressed/vmlinux`, generates `cpustr.h` via host tool, extracts compressed-kernel symbol offsets via `nm`+`sed`, and concatenates `setup.bin` with `vmlinux.bin` to form `bzImage`.
- Integration role: turns real-mode bootstrap code plus protected/long-mode decompressor into bootable x86 images and optionally packages them into media/ISO artifacts via `genimage.sh`.
- Risks: object link order matters for video probing (`video-vga.o` before `video-vesa.o` before `video-bios.o`); `bzImage` is created by raw concatenation, so setup/compressed image formats and size assumptions are brittle.
- Study notes: `zoffset.h` exports symbols like `startup_32`, `input_data`, `_end`, etc. from the compressed kernel for real-mode header code; external tools like `syslinux` and possibly OVMF are assumed for image generation.
