# Research: sources/bpf-next/drivers/pwm/pwm-rz-mtu3.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-rz-mtu3.c`
- Purpose: PWM frontend for the Renesas RZ/G2L MTU3a MFD timer block, exposing 12 logical PWMs backed by 7 hardware channels with shared counters/prescalers.
- Key pieces: `channel_map[]` maps logical PWM numbers to hardware channels and IO counts; `user_count[]`, `enable_count[]`, and `prescale[]` track shared-channel ownership; helpers read/write paired TGR registers and infer enabled state from both MTU enable and TIOR output-enable bits.
- Behavior/integration: `request/free` coordinate with parent MTU channel allocation via `rz_mtu3_request_channel()`; `config()` computes cycle counts from a parent clock rate, enforces shared-prescaler rules, may temporarily enable runtime PM when writing disabled channels, and `enable/disable` manipulate TIOR plus shared channel start/stop.
- Risks/study notes: shared-channel constraints are the main complexity, especially `-EBUSY` when sibling IOs need incompatible prescalers/periods; driver hardcodes normal polarity even though hardware can do more.
