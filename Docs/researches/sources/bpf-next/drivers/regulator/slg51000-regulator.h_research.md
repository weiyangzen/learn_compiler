# Research: sources/bpf-next/drivers/regulator/slg51000-regulator.h

Source group: `group-003132-4d4b891def3e`
Grouped report: `Docs/researches/groups/group-003132-4d4b891def3e_research.md`

## `sources/bpf-next/drivers/regulator/slg51000-regulator.h`
- Purpose: register map and bitfield definition header for the SLG51000 driver.
- Key symbols/config: defines the full 16-bit register address space used by the C driver, including SYSCTL, GPIO, LUT/MUX, power-sequencer, per-LDO config/event blocks, OTP, and global locks; bitfield macros give masks/shifts for status, fault, IRQ, voltage range, bypass mode, and lock bits.
- Dependencies/integration/risk notes: this header is the ABI contract between driver logic and hardware register layout; the `.c` file depends on names like `SLG51000_SEL_VRANGE_MASK`, `SLG51000_EVT_ILIM_FLAG_MASK`, and `SLG51000_SYSCTL_MATRIX_CONF_A`; study risk is maintenance drift, because incorrect register constants or masks would silently corrupt dynamic descriptor initialization and IRQ decoding.
