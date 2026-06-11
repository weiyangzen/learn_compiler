# Research: sources/bpf-next/tools/testing/selftests/kho/vmtest.sh

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/kho/vmtest.sh`
- Purpose: end-to-end KHO VM harness that configures/builds a kernel, installs headers, builds a static initramfs with `init.c`, boots QEMU, and checks for `"KHO restore succeeded"` in serial output.
- Important symbols: `build_kernel()`, `mkinitrd()`, `run_qemu()`, `target_to_arch()`, sourced `ktap_helpers.sh`, target-specific `*.conf`.
- Dependencies/config: kernel source tree, build directory, `make`, `gen_init_cpio`, QEMU, static cross-compiler toolchain, Kconfig options `CONFIG_KEXEC_HANDOVER*`, `CONFIG_TEST_KEXEC_HANDOVER`, debug options.
- Integration role: full-system integration test for kernel handover, not just a unit test.
- Risks: assumes availability of KVM/HVF/TCG accelerators in QEMU command; `mkinitrd()` references `$build_dir/usr/gen_init_cpio` from function scope without a local parameter, relying on dynamic shell variable visibility from `main`.
- Study notes: the script deliberately embeds the just-built kernel inside the initrd, so the guest kexecs the same artifact it initially booted.
