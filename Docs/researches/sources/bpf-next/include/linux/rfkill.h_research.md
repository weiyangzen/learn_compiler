# Research: sources/bpf-next/include/linux/rfkill.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/rfkill.h`
Purpose: public kernel API for rfkill device allocation, registration, state reporting, polling, and LED trigger integration. Key items are `struct rfkill_ops`, allocation/registration APIs, state setters like `rfkill_set_hw_state_reason()` and `rfkill_set_sw_state()`, queries like `rfkill_blocked()`, optional compile-time stubs, and `CONFIG_RFKILL_LEDS` helpers. Integration role is to standardize how radio-capable drivers expose hardware/software kill-switch state to the core and userspace. Risks: soft vs hard block semantics matter, shared state can be updated from callbacks or interrupt context, and disabled-config stubs may hide missing functionality if callers do not check for `ERR_PTR(-ENODEV)`.
