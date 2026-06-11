# Research: sources/bpf-next/Makefile

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/Makefile`
- Purpose: top-level Linux kernel/Kbuild entrypoint for version `7.1.0-rc2`; orchestrates in-tree, out-of-tree, and external module builds, config flows, tool bootstrap, packaging, cleaning, docs, Rust, DT, selftests, and final `vmlinux`/module linkage.
- Important symbols/config: `KBUILD_OUTPUT`/`O=`, `KBUILD_EXTMOD`/`M=`, `ARCH`, `CROSS_COMPILE`, `LLVM`, `KBUILD_VERBOSE`, `KBUILD_CHECKSRC`, `KBUILD_CLIPPY`, `KBUILD_MODULES`, `KBUILD_BUILTIN`, `LDFLAGS_vmlinux`, `KBUILD_*FLAGS`, `RUSTC_BOOTSTRAP`, `CLIPPY_CONF_DIR`, `KERNELRELEASE`, `KBUILD_IMAGE`, `INSTALL_*`.
- Dependencies: includes `scripts/Kbuild.include`, `scripts/subarch.include`, `scripts/Makefile.compiler`, optional `scripts/Makefile.clang`, `arch/$(SRCARCH)/Makefile`, and many feature-specific script makefiles; shells out to toolchain binaries, `scripts/*`, `tools/*`, `Documentation/*`, `rust/*`.
- Integration role: central policy layer connecting Kconfig outputs (`include/config/auto.conf*`) to actual compile/link flags and to architecture makefiles; also exports the environment consumed by sub-makes and external module builds.
- Risks: behavior is heavily target-sensitive (`mixed-build`, single-target, out-of-tree, external-module paths); flag ordering matters, especially after `scripts/Makefile.gcc-plugins`; many correctness/security features are injected here (`CFI`, `LTO`, stack init, stack protector, shadow call stack, RELR).
- Study notes: read this as phased control flow: early recursion/output-dir normalization, config-target split, toolchain setup, arch include, config sync, feature-flag assembly, then concrete targets (`prepare`, `vmlinux`, `modules`, `clean`).
