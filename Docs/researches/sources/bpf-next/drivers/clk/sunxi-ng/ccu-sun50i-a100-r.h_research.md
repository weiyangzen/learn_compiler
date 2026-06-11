# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-a100-r.h

Source group: `group-001186-079b6367ea0d`
Grouped report: `Docs/researches/groups/group-001186-079b6367ea0d_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-a100-r.h`
A100 R-domain ID header. It imports dt-binding clock/reset headers, pins `CLK_R_CPUS` and `CLK_R_AHB` indices explicitly, skips one index for an externally exported `APB1`, defines `CLK_R_APB2`, and computes `CLK_NUMBER` from the last RTC bus clock.

This is another ABI bookkeeping layer for the onecell export table. The main study point is the intentional numbering gap: consumers rely on dt-binding numbering, not on contiguous local declarations. Risk is accidental reuse of the reserved/implicit slot if the driver is extended.
