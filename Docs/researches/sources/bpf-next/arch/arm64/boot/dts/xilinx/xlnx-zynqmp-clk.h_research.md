# Research: sources/bpf-next/arch/arm64/boot/dts/xilinx/xlnx-zynqmp-clk.h

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/xilinx/xlnx-zynqmp-clk.h`
Purpose: clock ID binding header for ZynqMP firmware-controlled clocks. It assigns numeric IDs for PLLs, buses, peripheral refs, mux internals, and derived clocks.

Important symbols/configuration: IDs span major PLLs (`IOPLL`, `RPLL`, etc.), fabric/bus clocks, GEM/UART/SPI/I2C/CAN/USB/PL clocks, and internal mux/pre/post-divider nodes (`*_INT`, `*_PRE_SRC`, `*_POST_SRC`). Integration role is DT/firmware/clock-driver ABI when referencing clocks exposed by the ZynqMP firmware layer.

Risks/study notes: this is a large flat namespace, so numeric stability matters. Internal clock nodes and public peripheral clocks coexist; DTS authors generally need consumer-facing IDs, while driver/firmware code may use the more internal ones too.
