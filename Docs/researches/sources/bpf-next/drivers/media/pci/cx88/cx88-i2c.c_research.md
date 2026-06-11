# Research: sources/bpf-next/drivers/media/pci/cx88/cx88-i2c.c

Source group: `group-002163-4840cc842886`
Grouped report: `Docs/researches/groups/group-002163-4840cc842886_research.md`

## `sources/bpf-next/drivers/media/pci/cx88/cx88-i2c.c`
Purpose: implements the cx88 primary on-chip I2C bus as a bit-banged adapter over `MO_I2C`, plus optional bus scan and a board-specific tuner write during init.

Important symbols/configuration: module params `i2c_debug`, `i2c_scan`, `i2c_udelay`; GPIO-like bit ops `cx8800_bit_setscl/setsda/getscl/getsda`; `cx8800_i2c_algo_template`; `i2c_devs[]` scan labels; exported init entry `cx88_i2c_init()`.

Dependencies: `cx88.h` register helpers/macros, Linux `i2c-algo-bit`, V4L2 core state in `struct cx88_core`, PCI parent device. Uses `i2c_bit_add_bus()`, `i2c_transfer()`, `i2c_master_recv()`.

Integration role: populates `core->i2c_adap`, `core->i2c_algo`, and `core->i2c_client` so tuner/demod/RTC/IR subdevices in other cx88 files can probe on the internal bus. Special-cases Hauppauge HVR1300/3000/4000 to enable analog demod via an I2C write before higher-level drivers attach.

Risks: bus timing is module-tunable and only clamped to `>=5`, so incorrect delay selection can still affect marginal hardware; scan uses zero-length receives and mutates the shared `i2c_client.addr`; board bring-up depends on hardcoded magic bytes in `tuner_data`.

Study notes: note the read-after-write flushes on `MO_I2C`; `core->i2c_rc` is the shared success/failure gate consumed elsewhere.
