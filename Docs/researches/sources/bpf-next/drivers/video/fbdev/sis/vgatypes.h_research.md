# Research: sources/bpf-next/drivers/video/fbdev/sis/vgatypes.h

Source group: `group-003501-c83da4db70e2`
Grouped report: `Docs/researches/groups/group-003501-c83da4db70e2_research.md`

## `sources/bpf-next/drivers/video/fbdev/sis/vgatypes.h`
- Small foundational type header for the universal mode-switching code. It defines the chip-family enum and the `SISIOADDRESS` / `SISIOMEMTYPE` typing used by register and MMIO structures elsewhere.
- Important symbols:
  - `typedef enum _SIS_CHIP_TYPE` enumerates supported SiS/XGI generations, including aliased numeric placements such as `SIS_660 = 35`, `SIS_340 = 55`, `XGI_20 = 75`.
  - `SISIOMEMTYPE` is temporarily blank, then redefined to `__iomem` after including `<linux/types.h>`, letting shared headers annotate pointers portably.
  - `SISIOADDRESS` is `unsigned long`, used for IO port base/register address fields in `SiS_Private`.
- Dependencies: only `<linux/types.h>` from the kernel plus downstream consumers like `vstruct.h`.
- Integration role:
  - Provides the chip identity vocabulary used throughout the driver and mode-setting library.
  - Its enum values are effectively part of internal ABI between `sis_main.c`, `sis.h`, and the universal SiS mode code.
- Risks:
  - Sparse typing: `unsigned long` for IO addresses is architecture-sensitive and assumes consumer code handles width safely.
  - Explicit enum value jumps imply compatibility constraints; changing them would break table lookups and chip comparisons.
- Study notes:
  - This file is small, but the enum ordering matters because many comparisons in `sis_main.c` use numeric ranges like `chip >= SIS_661` or `chip >= XGI_20`.
