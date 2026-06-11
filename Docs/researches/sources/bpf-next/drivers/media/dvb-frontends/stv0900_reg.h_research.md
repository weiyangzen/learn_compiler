# Research: sources/bpf-next/drivers/media/dvb-frontends/stv0900_reg.h

Source group: `group-002124-080b366061bc`
Grouped report: `Docs/researches/groups/group-002124-080b366061bc_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stv0900_reg.h`
Purpose: register map for the STV0900 dual satellite demodulator. It defines raw register addresses, bitfield encodings, and demod-bank aliases used by the rest of the driver for all low-level I/O.

- Core indirection is `shiftx(x, demod, shift)`, with `REGx()` and `FLDx()` wrapping it. The scheme lets one codepath use `P1_*` symbolic names while transparently remapping to the other demod bank when `demod == 1`.
- The file is split into global control blocks and two mostly mirrored per-demod banks:
  - Global/common: chip ID, DAC, IRQ mask/status, I2C repeater, GPIO/IO pad config, PLL/clocking, DiSEqC/FSK, TS mux/general settings, LDPC/BCH config.
  - `P2_*` bank: demod 2 acquisition, carrier/timing recovery, equalizer, tuner control, packet delineation, TS output, BER/error counters.
  - `P1_*` bank: same functional pipeline for demod 1, plus many convenience aliases like `CFR2`, `HEADER_MODE`, `TSFIFO_LINEOK`, `ALGOSWRST`, `RST_HWARE` that higher-level code uses directly.
- Important configuration symbols:
  - Search/acquisition: `DMDCFGMD`, `CFRINIT*`, `SFRINIT*`, `TMGCFG*`, `CARFREQ`, `CORRELABS`, `KREFTMG`.
  - Standard detection/status: `HEADER_MODE`, `DEMOD_MODCOD`, `DEMOD_TYPE`, `LOCK_DEFINITIF`, `TMGLOCK_QUALITY`.
  - FEC/TS readiness: `PKTDELIN_LOCK`, `LOCKEDVIT`, `TSFIFO_LINEOK`, `ERRCTRL*`, `FBER*`.
  - Tuner/DiSEqC control: `TNRCFG*`, `TNRBW`, `DISTXCTL`, `DISRXCTL`.
- The header depends on callers having a `demod` variable in scope; many aliases are macros, not functions, so name/scope discipline is part of the ABI of this header.
- Integration role: this is the binary-tooling boundary for the driver. Every register access in `stv0900_sw.c` and related files ultimately uses these fixed numeric encodings.
- Risks:
  - Macro-heavy interface has no type safety and silently depends on local variable names.
  - Many magic shifts such as `0x200`, `0x2000000`, `0x10`, `-1`, `-0x10000`; using the wrong helper can target the wrong bank or wrong field bits.
  - Some addresses intentionally alias distinct meanings (`P1_TNRLAUNCH` and `P1_TNRLD` share `0xf4f0`), which is correct for hardware but easy to misuse in software.
  - The mirrored P1/P2 layout encourages copy/paste errors; some fields are defined only in one bank or only via convenience aliases.
- Study notes: track the acquisition path by following the register groups in order: demod mode/state, carrier init, symbol-rate window, timing loop, FEC/packet lock, then TS/error reporting. `STV0900_NBREGS` and `STV0900_NBFIELDS` document the scale of the map.
