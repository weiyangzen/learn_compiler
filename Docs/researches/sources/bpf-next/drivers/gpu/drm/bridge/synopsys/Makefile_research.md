# Research: sources/bpf-next/drivers/gpu/drm/bridge/synopsys/Makefile

Source group: `group-001619-5123573a3aed`
Grouped report: `Docs/researches/groups/group-001619-5123573a3aed_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/Makefile`
Purpose: build map from Kconfig symbols to Synopsys bridge object files.

Important symbols/configuration:
- Core objects: `dw-dp.o`, `dw-hdmi.o`, `dw-hdmi-qp.o`, `dw-mipi-dsi.o`, `dw-mipi-dsi2.o`.
- Optional subdrivers: `dw-hdmi-ahb-audio.o`, `dw-hdmi-gp-audio.o`, `dw-hdmi-i2s-audio.o`, `dw-hdmi-cec.o`.

Dependencies/integration:
- Mirrors the Kconfig partitioning exactly.
- Confirms `dw-dp.c` and `dw-hdmi-qp.c` are library-style bridge implementations, not standalone platform drivers in this subset.

Risks:
- None in logic; this file is purely build wiring.

Study notes:
- Useful for locating which features are independently modularized versus compiled into the core bridge library.
