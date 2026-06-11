# Research: sources/bpf-next/rust/Makefile

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/Makefile`
Purpose: Build orchestration for the kernel Rust subsystem, including crates, proc-macros, generated bindings, rustdoc, doctests, helper exports, and special linker/object-tool handling.

Important symbols/configuration: `obj-$(CONFIG_RUST)`, `always-*`, `rustdoc-*`, `rusttestlib-*`, `bindgen_*`, `rule_rustc_library`, `redirect-intrinsics`, `exports_*_generated.h`. Behavior changes with `CONFIG_RUST_INLINE_HELPERS`, `CONFIG_RUST_KERNEL_DOCTESTS`, `CONFIG_CC_IS_CLANG`, `CONFIG_MODVERSIONS`, `CONFIG_LTO`, architecture selectors, and Rust version probes.

Dependencies/integration: Pulls from kernel build vars (`rust_flags`, `c_flags`, `HOSTCC`, `LLVM_LINK`, `OBJCOPY`, `objtool`), generates Rust bindings from C headers/helpers, builds proc-macro support crates (`proc_macro2`, `quote`, `syn`), and exports Rust-visible symbols for modules.

Risks: High build fragility from toolchain-version conditionals, GCC-vs-libclang bindgen compatibility hacks, ABI workarounds, and custom target/sysroot handling. Helper inlining vs separate object generation materially affects symbol export and codegen paths.

Study notes: The main flow is: build `core`/`compiler_builtins`/FFI, generate bindings, compile proc macros, compile kernel crates, optionally link helper bitcode, then export symbols. The file is also the ABI contract for how Rust code reaches C helpers and compiler intrinsics.
