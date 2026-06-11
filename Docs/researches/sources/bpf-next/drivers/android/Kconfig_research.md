# Research: sources/bpf-next/drivers/android/Kconfig

Source group: `group-001037-43761e4993bf`
Grouped report: `Docs/researches/groups/group-001037-43761e4993bf_research.md`

## `sources/bpf-next/drivers/android/Kconfig`
Purpose: Kconfig menu for Android Binder kernel support, binderfs, default binder device naming, and Binder allocator KUnit tests.

Important symbols/configuration: `ANDROID_BINDER_IPC` is the C Binder driver; `ANDROID_BINDER_IPC_RUST` is a mutually exclusive Rust implementation (`depends on RUST && MMU && !ANDROID_BINDER_IPC`). `ANDROID_BINDERFS` depends on the C Binder driver. `ANDROID_BINDER_DEVICES` is a string defaulting to `binder,hwbinder,vndbinder` and works with either C or Rust Binder. `ANDROID_BINDER_ALLOC_KUNIT_TEST` depends on C Binder + KUnit.

Dependencies: MMU for Binder, NET for the C Binder driver, RUST for the Rust Binder driver, and KUnit for allocator tests.

Integration role: Defines build-time feature matrix and indicates that binderfs and alloc tests are currently tied to the C implementation.

Risks: Mutual exclusion between C and Rust Binder is explicit; dependent options like binderfs cannot currently ride on the Rust driver path.

Study notes: The help text clarifies that `ANDROID_BINDER_DEVICES` configures initial binder device node names and therefore binder contexts.
