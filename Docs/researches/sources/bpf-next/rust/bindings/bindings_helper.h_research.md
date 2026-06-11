# Research: sources/bpf-next/rust/bindings/bindings_helper.h

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/bindings/bindings_helper.h`
Purpose: Aggregates C headers and constant helpers used by `bindgen` to generate Rust bindings.

Important symbols/configuration: Large include set for kernel subsystems plus explicit constant aliases like `RUST_CONST_HELPER_GFP_KERNEL`, `RUST_CONST_HELPER_VM_*`; conditional includes/constants under `CONFIG_DRM_PANIC_SCREEN_QR_CODE`, `CONFIG_GPU_BUDDY`, `CONFIG_ANDROID_BINDER_IPC_RUST`.

Dependencies/integration: Consumed by the `bindgen` rules in `rust/Makefile`; output feeds `bindings_generated.rs`. The early `linux/hrtimer_types.h` include is a workaround for bindgen enum forward-reference issues.

Risks: Header ordering and config-dependent includes can silently change generated Rust types. The constant-helper section is ABI-relevant because downstream Rust code expects sanitized names and stable integer representations.

Study notes: Distinguish two roles: header surface selection and bindgen workarounds. The `RUST_CONST_HELPER_*` names are later rewritten by the Makefile to drop the prefix in generated Rust.
