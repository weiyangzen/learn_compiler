# Research: sources/bpf-next/rust/kernel/pwm.rs

Source group: `group-004166-009ce0a5fc64`
Grouped report: `Docs/researches/groups/group-004166-009ce0a5fc64_research.md`

## `sources/bpf-next/rust/kernel/pwm.rs`
- Purpose: Rust abstraction for the PWM subsystem, covering consumer-side waveform operations and provider-side PWM chip/ops registration.
- Important symbols: `Waveform`, `RoundingOutcome`, consumer `Device`, `RoundedWaveform<WfHw>`, provider trait `PwmOps`, `Adapter<T>` bridging Rust trait methods to C `pwm_ops`, `PwmOpsVTable`, `Chip<T>`, `UnregisteredChip`, `Registration`, and `module_pwm_platform_driver!`.
- Dependencies/integration: uses `bindings::pwm_*`, generic `device`/`devres`, `ARef` refcounting, `Opaque`, and `platform`-driver registration indirectly through the convenience module macro. `Chip::new` allocates a C `pwm_chip` plus Rust private data and wires a custom release callback.
- Risks: this file is FFI- and lifetime-heavy. Correctness depends on the private-data layout promised by `pwmchip_alloc`, the custom release path dropping Rust `T` exactly once, and serialization/deserialization of `T::WfHw` fitting within `PWM_WFHWSIZE`. Callback safety also assumes the PWM core guarantees valid parent-device state during ops.
- Study notes: the design cleanly splits consumer APIs (`Device::set_waveform/get_waveform/...`) from driver-provider APIs (`PwmOps`, `Chip::new/register`). `UnregisteredChip` is a one-shot staging type that prevents double registration and then hands cleanup to devres.
