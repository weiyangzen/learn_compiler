# Research: sources/bpf-next/include/linux/reset.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/reset.h`
Purpose: consumer-side reset control API, including bulk operations, optional/shared/exclusive acquisition modes, device-managed helpers, DT/fwnode lookup wrappers, and compile-time stubs when reset controllers are disabled. Important symbols are `struct reset_control_bulk_data`, flag bits, `enum reset_control_flags`, low-level getters like `__reset_control_get()`, action APIs (`reset_control_assert()`, `deassert()`, `reset()`), and the many inline convenience wrappers such as `devm_reset_control_get_exclusive_deasserted()`. Integration role is broad: almost every reset consumer driver uses this abstraction rather than talking to controller registers directly. Risks are semantic: shared vs exclusive controls behave differently, some helpers return `NULL` for optional resets while others return `ERR_PTR`, and the inline API surface is large enough to make misuse easy.
