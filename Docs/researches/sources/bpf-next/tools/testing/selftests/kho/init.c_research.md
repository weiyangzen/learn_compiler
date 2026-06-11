# Research: sources/bpf-next/tools/testing/selftests/kho/init.c

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/kho/init.c`
- Purpose: static initramfs `/init` program for the KHO test VM; mounts `debugfs`/`proc`, reloads the embedded kernel image with `kexec_file_load`, and either `RB_KEXEC`s or falls back to reboot.
- Important symbols: `mount_filesystems()`, local `kexec_file_load()` wrapper, `kexec_load()`, `KERNEL_IMAGE "/kernel"`, `COMMAND_LINE_SIZE`.
- Dependencies/config: raw syscall `__NR_kexec_file_load`, `/proc/cmdline`, embedded `/kernel`, `linux/kexec.h`.
- Integration role: guest-side handoff driver used by `vmtest.sh` to exercise kernel handover inside QEMU.
- Risks: assumes `/proc/cmdline` ends with newline and blindly writes `cmdline[len - 1] = 0`; if read fills the buffer or format changes, behavior is brittle. No detailed diagnostics on failure.
- Study notes: success is judged externally by serial log content, not by this program’s stdout.
