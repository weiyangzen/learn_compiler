# Research: sources/bpf-next/include/linux/mfd/altera-a10sr.h

Source group: `group-003773-cd2a25db241a`
Grouped report: `Docs/researches/groups/group-003773-cd2a25db241a_research.md`

## `sources/bpf-next/include/linux/mfd/altera-a10sr.h`
Purpose: MFD/shared definitions for the Altera Arria10 MAX5 System Resource chip.

Important symbols/configuration:
- Addressing model distinguishes write and read registers by parity using `WRITE_REG_MASK` and `READ_REG_MASK`.
- GPIO/register helper macros compute register offset and bit position from a logical GPIO number: `ALTR_A10SR_REG_OFFSET(X)`, `ALTR_A10SR_REG_BIT(X)`, `ALTR_A10SR_REG_BIT_MASK(X)`.
- Register map covers version, LEDs, pushbutton/DIP switches, power-good signals, FMC/PCIe power, resets, SFP control, I2C master select, warm reset, and PMBus.
- `struct altr_a10sr` just stores `device` and `regmap`.

Dependencies/integration:
- Includes completion/list/mfd core/regmap/slab headers, though the visible struct only needs device/regmap.
- Intended as the shared contract for MFD child drivers managing board-control resources.

Risks:
- Read/write register parity is nonstandard; callers must use the provided macros rather than assuming linear register semantics.
- Valid bit ranges for outputs/inputs are documented by comments and macros, not strong typing.

Study notes:
- The GPIO math macros are the most important implementation detail; they encode the chip’s odd/even register layout.
- This header is board-management oriented, not a PMIC in the usual regulator sense.
