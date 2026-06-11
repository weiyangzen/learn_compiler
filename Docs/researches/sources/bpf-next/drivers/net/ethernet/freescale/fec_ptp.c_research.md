# Research: sources/bpf-next/drivers/net/ethernet/freescale/fec_ptp.c

Source group: `group-002454-c8582159cdf7`
Grouped report: `Docs/researches/groups/group-002454-c8582159cdf7_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fec_ptp.c`
Purpose: PTP/1588 support for the generic FEC ENET driver, including cyclecounter/timecounter integration, PPS/perout generation, and hardware timestamp config.

Important symbols/configuration:
- Register block offsets and control bits are local to this file: `FEC_ATIME_*`, `FEC_TCSR/TCCR`, `FEC_T_CTRL_*`, compare/timer mode fields.
- `fec_ptp_read` is the cyclecounter read callback; it captures the hardware timer and applies the capture-delay workaround via `FEC_QUIRK_BUG_CAPTURE`.
- `fec_ptp_start_cyclecounter`, `fec_ptp_adjfine`, `fec_ptp_adjtime`, `fec_ptp_gettime`, and `fec_ptp_settime` implement the PHC core operations.
- PPS/perout control is handled by `fec_ptp_enable_pps`, `fec_ptp_pps_perout`, `fec_ptp_enable`, and `fec_pps_interrupt`.
- Driver state save/restore across MAC resets is explicit in `fec_ptp_save_state` and `fec_ptp_restore_state`.

Dependencies:
- Uses Linux PTP clock APIs, hrtimers, cyclecounter/timecounter, and driver-private state from `fec.h`.
- Called from `fec_main.c` during init/restart/stop and hardware timestamp ioctl handling.

Integration role:
- Extends the generic FEC driver when `bufdesc_ex` and a PTP clock are available.
- Bridges hardware timestamp bits in enhanced descriptors with kernel PHC and `SIOCSHWTSTAMP` behavior.

Risks:
- Hardware only exposes a 31-bit counter; correctness depends on periodic `timecounter_read` in `fec_time_keep` to avoid wrap ambiguity.
- PPS/perout scheduling contains edge-condition handling for start times near current time and for starts beyond the 31-bit comparison horizon.
- PTP clock access is serialized by both `ptp_clk_mutex` and `tmreg_lock`; ordering bugs here would be painful.

Study notes:
- The file mixes three concerns: PHC timekeeping, output waveform generation, and RX/TX timestamp enable flags.
- Reset persistence is a key design detail because the MAC reset path in `fec_main.c` would otherwise destroy PTP state.
