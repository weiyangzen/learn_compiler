# Research: sources/bpf-next/drivers/net/ipa/ipa_uc.c

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_uc.c`
- Purpose: minimal support for the IPA embedded microcontroller: shared-memory access, interrupt handling, one-time proxy power management, and panic notification.
- Important symbols: `struct ipa_uc_mem_area` is the AP/uC ABI in IPA SRAM; `ipa_uc_shared()` locates it via `IPA_MEM_UC_SHARED`; `ipa_uc_interrupt_handler()` demuxes `IPA_IRQ_UC_0/1`; `ipa_uc_power()` takes a first-boot-only runtime-PM reference; `send_uc_command()` writes the shared command block then pokes `IPA_IRQ_UC`.
- Dependencies/integration: uses `ipa_mem_find()`, runtime PM (`pm_runtime_get_sync`, `pm_runtime_put_autosuspend`), `ipa_interrupt_enable/disable()`, `ipa_power_retention()`, and register helpers for `IPA_IRQ_UC`. `ipa_uc_response_hdlr()` only meaningfully handles `INIT_COMPLETED`.
- Risks: `ipa_uc_power()` uses a function-static `already`, so “only first boot” is global to the module, not per-`struct ipa`; that is intentional-looking but easy to misread. Shared-memory access assumes the `IPA_MEM_UC_SHARED` region exists and matches the documented ABI.
- Study notes: this code is more about protocol framing and power sequencing than feature offload; unsupported response/event codes only log warnings.
