# Research: sources/bpf-next/drivers/media/dvb-frontends/stv0367_regs.h

Source group: `group-002123-ad9d8bf2db4f`
Grouped report: `Docs/researches/groups/group-002123-ad9d8bf2db4f_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stv0367_regs.h`
- Purpose: pure hardware register map for the STV0367 demodulator family, covering both terrestrial (`R367TER_` / `F367TER_`) and cable (`R367CAB_` / `F367CAB_`) blocks in one header.
- Important symbols/configuration: `R...` macros are raw 16-bit register addresses; `F...` macros encode register address plus bitmask in a single 32-bit constant such as `0xf00000ff`, matching the common “field label” pattern used by frontend drivers for generic bit extract/write helpers.
- Structure: the file is organized by hardware functional areas rather than code logic: chip ID / I2C repeater / top control, GPIO and clocking, AGC and carrier/timing loops, TPS / Viterbi / FEC / TS FIFO, then a second cable-specific namespace starting again at `R367CAB_ID`.
- Dependencies/integration role: this header is ABI-like driver data for the chip register interface. It is intended to be consumed by implementation code that knows how to interpret the `F...` encoding and perform masked register IO over I2C.
- Risks: this is highly typo-sensitive firmware-style data; several visible names are inconsistent or misspelled (`STATUS_INV_SPECRUM`, `ALPHA_NOPISE_FREQ`, mixed-case hex suffixes), so grep-based maintenance is error-prone. TER and CAB reuse the same numeric address space, so callers must keep the namespaces strictly separated.
- Study notes: treat this as the chip’s register contract, not business logic. For review, scan by subsystem prefixes (`AGC`, `SYR`, `TRL`, `CRL`, `TS*`, `FEC*`) and remember that many “reserved/free/debug” fields exist and should not be repurposed casually.
