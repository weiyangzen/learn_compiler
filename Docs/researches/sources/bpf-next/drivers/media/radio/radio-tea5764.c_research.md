# Research: sources/bpf-next/drivers/media/radio/radio-tea5764.c

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/radio-tea5764.c`
- Purpose: I2C FM-radio driver for the NXP TEA5764, with power, tune, mono/stereo, and mute control.
- Key symbols/config: `tea5764_regs` mirrors the chip register map, `tea5764_i2c_read()/write()` marshal the packed register structs, `tea5764_power_up()/power_down()`, `tea5764_tune()`, and `tea5764_set_audout_mode()` implement the core policy; module params `use_xtal` and `radio_nr`.
- Dependencies/integration: I2C client driver with V4L2 radio/control plumbing; no RDS userspace interface despite register definitions and TODO comments.
- Risks/study notes: `vidioc_s_frequency()` treats `frequency == 0` as a legacy power-down request and returns `-EINVAL` after doing it, which is intentionally non-compliant; register access is stateful and depends on cached `radio->regs`, so read-before-use patterns matter.
