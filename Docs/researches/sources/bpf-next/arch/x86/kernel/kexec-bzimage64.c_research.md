# Research: sources/bpf-next/arch/x86/kernel/kexec-bzimage64.c

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/kexec-bzimage64.c`
- Purpose: file-based kexec loader for x86_64 bzImage kernels, including boot params construction, initrd/cmdline placement, EFI/DTB/IMA/KHO setup-data carryover, and purgatory register setup.
- Key symbols/config: probe/load/cleanup ops in `kexec_bzImage64_ops`; low-address constraints `MIN_*`; helpers `setup_cmdline()`, `setup_e820_entries()`, `setup_rng_seed()`, `setup_efi_state()`, `setup_dtb()`, `setup_ima_state()`, `setup_kho()`, `setup_boot_parameters()`, `bzImage64_probe()`, `bzImage64_load()`.
- Dependencies/integration: uses `kexec_add_buffer()`, purgatory symbol APIs, `boot_params`, EFI runtime map helpers, device tree carryover under `CONFIG_OF_FLATTREE`, crash dump helpers under `CONFIG_CRASH_DUMP`, and kexec handover/IMA config gates.
- Risks/study notes: multiple command-line length checks guard appended `elfcorehdr=` and `dmcryptkeys=` strings; bootparam buffer ownership is deferred through `bzimage64_data`; setup-data sizing is manual and offset-driven, so future appended metadata must keep those increments consistent.
