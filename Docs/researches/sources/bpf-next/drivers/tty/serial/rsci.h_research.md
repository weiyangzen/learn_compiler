# Research: sources/bpf-next/drivers/tty/serial/rsci.h

Source group: `group-003386-01eff32783bd`
Grouped report: `Docs/researches/groups/group-003386-01eff32783bd_research.md`

## `sources/bpf-next/drivers/tty/serial/rsci.h`
Purpose: Tiny header exposing the RSCI `sci_of_data` descriptors to the rest of the SH-SCI subsystem.

Important symbols/configuration:
- Includes `sh-sci-common.h`.
- Declares:
  - `of_rsci_rzg3e_data`
  - `of_rsci_rzg3l_data`
  - `of_rsci_rzt2h_data`

Dependencies/integration:
- Exists as the link point between `rsci.c` and code that matches/instantiates Renesas SCI ports from DT data.

Risks:
- No logic here; correctness depends entirely on matching the declared objects with definitions in `rsci.c`.

Study notes:
- This header is part of the variant-registration surface, not a standalone API.
