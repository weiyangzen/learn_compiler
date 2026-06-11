# Research: sources/bpf-next/drivers/android/binder/Makefile

Source group: `group-001038-50d198a5b544`
Grouped report: `Docs/researches/groups/group-001038-50d198a5b544_research.md`

## `sources/bpf-next/drivers/android/binder/Makefile`
- Purpose: builds the Rust Binder implementation objects under `drivers/android/binder/` when `CONFIG_ANDROID_BINDER_IPC_RUST` is enabled.
- Important configuration:
  - `ccflags-y += -I$(src)` adds the local source directory to include paths, explicitly noted as needed for trace events.
  - `obj-$(CONFIG_ANDROID_BINDER_IPC_RUST) += rust_binder.o` gates the Rust Binder aggregation object on Kconfig.
  - `rust_binder-y := rust_binder_main.o rust_binderfs.o rust_binder_events.o` defines the object list linked into `rust_binder.o`.
- Dependencies/integration role: this file only exposes the build composition; it shows that Rust Binder support is modular and separate from the monolithic `binder.c` path shown above.
- Risks:
  - Include-path coupling for trace events suggests local header layout matters; moving headers or generated trace artifacts can break builds.
  - The file gives no fallback or mixed-mode detail, so the exact coexistence with the C path is outside the visible subset.
- Study notes:
  - This is a build manifest, not behavior. Its main value is telling you that the Rust subset is intentionally split into main logic, binderfs integration, and event tracing units.
