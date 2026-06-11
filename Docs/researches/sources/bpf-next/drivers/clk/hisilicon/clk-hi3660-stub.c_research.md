# Research: sources/bpf-next/drivers/clk/hisilicon/clk-hi3660-stub.c

Source group: `group-001101-061f4724f938`
Grouped report: `Docs/researches/groups/group-001101-061f4724f938_research.md`

## `sources/bpf-next/drivers/clk/hisilicon/clk-hi3660-stub.c`
Purpose: mailbox-backed stub clock provider for Hi3660 dynamic domains (CPU clusters, GPU, DDR), intended to proxy rate changes to firmware/LPM3.

Important symbols/configuration: `DEFINE_CLK_STUB` macro, `hi3660_stub_clk`, global mailbox channel `stub_clk_chan`, shared SRAM offset `HI3660_STUB_CLOCK_DATA`, ops `hi3660_stub_clk_recalc_rate()/determine_rate()/set_rate()`, static stub clock array, OF provider callback `hi3660_stub_clk_hw_get()`, and `subsys_initcall` driver registration.

Dependencies: mailbox framework, shared memory/MMIO window exposing firmware-written frequencies, common clock framework, dt-binding IDs.

Integration role: exposes clocks whose true control lives in firmware; Linux sends rate commands over mailbox and reads back effective rates from shared SRAM.

Risks: `set_rate()` does not wait for mailbox completion or firmware acknowledgment; `mbox_send_message()` return value is ignored; shared globals (`freq_reg`, `stub_clk_chan`) imply one-instance assumptions. Returned rates use `CLK_GET_RATE_NOCACHE`, so consumers will hit shared memory frequently.

Study notes: this is intentionally not a hardware register clock driver. It is a firmware proxy with a very small API surface.
