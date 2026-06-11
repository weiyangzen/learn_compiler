# Research: sources/bpf-next/sound/soc/codecs/max98373-sdw.h

Source group: `group-004293-aadc6f932fbd`
Grouped report: `Docs/researches/groups/group-004293-aadc6f932fbd_research.md`

## `sources/bpf-next/sound/soc/codecs/max98373-sdw.h`
Purpose: SoundWire-only register address header for MAX98373 control port and data port register blocks.

Important symbols/configuration:
- Defines SCP register range `0x0040`-`0x0070`.
- Defines Data Port 1 and 3 init/control registers plus bank 0/bank 1 channel/sample/offset/HCTRL blocks.
- Separates SDW datapath register naming from the generic codec register map in `max98373.h`.

Dependencies/integration:
- Included by `max98373-sdw.c` and includes `max98373.h` for shared codec register definitions and private state.
- No logic; purely ABI-like register naming for SDW-specific access.

Risks:
- Two macros share the name pattern `MAX98373_R0060_SCP_FRAME_CTLR` and `MAX98373_R0070_SCP_FRAME_CTLR`; the naming mirrors hardware but is easy to confuse in reviews.
- Any mismatch with datasheet bank/register layout would corrupt SDW regmap defaults and readable/volatile ranges.

Study notes:
- This header is the SDW extension layer; everything here is transport-specific, while DSP/amp/ADC registers remain in the common header.
