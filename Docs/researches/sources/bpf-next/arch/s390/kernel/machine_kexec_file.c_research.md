# Research: sources/bpf-next/arch/s390/kernel/machine_kexec_file.c

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/machine_kexec_file.c`
Purpose: shared s390 `kexec_file_load` composition logic, signature verification, purgatory symbol patching, IPL report construction, and purgatory relocation application.

Important symbols/configuration: `kexec_file_loaders[]`; `s390_verify_sig()` validates module-style PKCS#7 trailers when `ipl_secure_flag` is set; `kexec_file_add_components()` assembles kernel, cmdline, initrd, purgatory, and IPL report into a `struct s390_load_data`; relocation hook `arch_kexec_apply_relocations_add()` handles purgatory ELF RELA sections.

Dependencies: module signature trailer format, PKCS#7 verification keyrings, crashkernel base, `ipl_report_*` helpers from `ipl.c`, lowcore layout (`ipl_parmblock_ptr`), generic kexec purgatory APIs, `arch_kexec_do_relocs()` from `machine_kexec_reloc.c`.

Integration role: common backend used by both ELF and raw-image loaders; also owns post-load cleanup of the temporary IPL report buffer.

Risks: command-line bounds checking depends on kernel-provided `parmarea.max_command_line_size`; when `kernel_mem == 0`, the code overwrites the in-memory kernel image start with a synthetic restart PSW, which is subtle and architecture-specific; cert-list parsing trusts lengths from boot data enough to walk the buffer.

Study notes: `kexec_file_add_components()` is the central read; `arch_kexec_apply_relocations_add()` is the ABI-sensitive piece for purgatory relocation handling.
