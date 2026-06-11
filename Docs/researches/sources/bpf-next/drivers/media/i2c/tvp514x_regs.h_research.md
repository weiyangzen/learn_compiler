# Research: sources/bpf-next/drivers/media/i2c/tvp514x_regs.h

Source group: `group-002152-9eff54f081c2`
Grouped report: `Docs/researches/groups/group-002152-9eff54f081c2_research.md`

## `sources/bpf-next/drivers/media/i2c/tvp514x_regs.h`
- Purpose: register, token, and bit-definition header for the `tvp514x` decoder family.
- Important symbols/config: defines the whole register space (`REG_*`), chip ID constants, video-standard encoding bits, status-lock bits, and the `struct tvp514x_reg` script format with `TOK_WRITE/TOK_TERM/TOK_DELAY/TOK_SKIP`.
- Study notes/risks: this header is effectively part of the driver’s configuration DSL, since init/power sequences are arrays of `struct tvp514x_reg`; the driver indexes the cached register array by raw register number, so the one-register-per-slot assumption in this header is part of its ABI.
