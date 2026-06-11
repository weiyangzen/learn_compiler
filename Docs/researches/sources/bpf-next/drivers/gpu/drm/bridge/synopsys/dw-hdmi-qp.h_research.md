# Research: sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-qp.h

Source group: `group-001619-5123573a3aed`
Grouped report: `Docs/researches/groups/group-001619-5123573a3aed_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-qp.h`
Purpose: register/bitfield definition header for the DW HDMI QP transmitter block.

Important symbols/configuration:
- Extensive MMIO map for reset, timers, I2C/DDC, SCDC, video/audio interfaces, packet scheduler, audio packetizer, CEC, eARC RX, and interrupt units.
- Bitfield helpers used directly by `dw-hdmi-qp.c`, including:
  - audio interface selection and format masks,
  - packet scheduler enables,
  - I2C interrupt/status bits,
  - CEC TX/RX/IRQ bits,
  - DVI/FRL operation-mode flags.

Dependencies/integration:
- Internal ABI for the QP implementation; `dw-hdmi-qp.c` is effectively the consumer of this register map.
- Also encodes hardware feature presence hints such as `CONFIG_CEC` and `CONFIG_AUD_UD` bits in `CONFIG_REG`.

Risks:
- Header is large and hardware-specific; any register definition error would silently affect multiple subsystems.
- No inline documentation beyond naming, so cross-checking against hardware manuals is important when extending behavior.

Study notes:
- Best used as a reference while reading `dw-hdmi-qp.c`; the C file’s logic maps almost one-to-one onto these register groups.
