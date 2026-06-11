# Research: sources/bpf-next/drivers/media/dvb-frontends/au8522_common.c

Source group: `group-002106-f2788ee1dbd3`
Grouped report: `Docs/researches/groups/group-002106-f2788ee1dbd3_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/au8522_common.c`
- Purpose: shared digital-side utilities for AU8522: raw register I/O, I2C gate control, hybrid-instance lifetime management, LED control, and basic power-mode transitions.
- Important symbols: `au8522_writereg/readreg`, `au8522_i2c_gate_ctrl`, `au8522_get_state/release_state`, `au8522_led_ctrl`, `au8522_init`, `au8522_sleep`.
- Dependencies: Linux I2C, DVB frontend, and an unseen `au8522_priv.h` defining `struct au8522_state`, mode enums, and hybrid-tuner helpers/macros. Notes here are limited to visible usage.
- Integration role: common layer shared by AU8522 digital and analog/V4L2 pieces; it manages the shared chip instance across multiple logical users.
- Risks: register helpers print on transfer mismatch but return `-1`/raw values inconsistently; shared hybrid instance logic means mode transitions can race conceptually between analog and digital users if higher layers are careless.
- Study notes: the code explicitly treats analog and digital users as multiplexed clients of one chip, which is the key architecture point for this family.
