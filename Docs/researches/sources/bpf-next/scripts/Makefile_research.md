# Research: sources/bpf-next/scripts/Makefile

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/scripts/Makefile`
- Purpose: top-level kbuild script for host-side helper programs under `scripts/`.
- Important configuration: `hostprogs-always-*` ties tool builds to kernel config options; `sorttable-objs` and `tracepoint-update-objs` declare multi-object host tools; Rust target generation emits `target.json` when `CONFIG_RUST` and supported arch are enabled.
- Dependencies/integration: threads tool-specific `HOSTCFLAGS`/`HOSTLDLIBS`, conditionally descends into subdirs like `gcc-plugins`, `genksyms`, `mod`, and preprocesses `module.lds` on demand.
- Risks/study notes: this file is central to build-tool bootstrapping. The generated Rust target path depends on `scripts/generate_rust_target` and `include/config/auto.conf`; `HOSTPKG_CONFIG` probes for libcrypto for `sign-file`.
