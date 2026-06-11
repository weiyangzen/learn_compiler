# Research: sources/bpf-next/drivers/media/pci/bt8xx/bttv-input.c

Source group: `group-002156-b921ea705144`
Grouped report: `Docs/researches/groups/group-002156-b921ea705144_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/bttv-input.c`
- Purpose: GPIO- and I2C-based infrared remote support for selected bttv boards, including polling remotes and one legacy RC5-over-GPIO decoder.
- Important symbols/config: module params `ir_debug`, `ir_rc5_remote_gap`; main entry points `bttv_input_init`, `bttv_input_fini`, `bttv_input_irq`, `init_bttv_i2c_ir`; state struct `bttv_ir` is defined in `bttvp.h`.
- Dependencies: rc-core, board IDs from `bttv.h`, GPIO helpers from `bttv-gpio.c`, I2C IR helper type `IR_i2c_init_data`, and kernel timers.
- Integration role: probe optionally creates I2C IR client devices, then initializes a GPIO remote decoder if `has_remote`; main IRQ handler delegates GPINT to `bttv_input_irq`.
- Risks: board-specific bit masks and keyup/keydown semantics are fragile and hand-coded. RC5 decoder timing is heuristic (`ir_rc5_remote_gap`, timer-based end detection), so jitter or board differences can misdecode. Polling mode trades CPU for simplicity.
- Study notes: there are two separate paths: GPIO raw key extraction (`ir_handle_key`/`ir_enltv_handle_key`) and RC5 pulse decoding (`bttv_rc5_irq`/`bttv_rc5_timer_end`). I2C IR support is mostly device instantiation, not decoding logic here.
