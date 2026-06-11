# Research: sources/bpf-next/include/dt-bindings/clock/k210-clk.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/k210-clk.h`
Kendryte K210 binding is a simple flat list of SoC clock IDs for CPU, SRAMs, AI/DMA/FFT, APB domains, serial audio, timers, crypto, GPIO/UART, and RTC, capped by `K210_NUM_CLKS`. The comment explicitly says values are arbitrary, so unlike some other vendors these are pure ABI indices, not register or topology encodings.
