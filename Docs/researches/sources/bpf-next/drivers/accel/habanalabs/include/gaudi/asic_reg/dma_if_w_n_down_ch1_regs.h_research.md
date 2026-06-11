# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_w_n_down_ch1_regs.h

Source group: `group-000990-6d49d5e767a3`
Grouped report: `Docs/researches/groups/group-000990-6d49d5e767a3_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_w_n_down_ch1_regs.h`
This is the channel-1 counterpart of the previous file: an auto-generated MMIO register dictionary for `DMA_IF_W_N_DOWN_CH1` (`RTR_CTRL` prototype). It exposes the same functional surface as channel 0, but with addresses moved into the `0x4C21xx` to `0x4C2CBx` range.

The symbol layout is structurally identical to `ch0`: permission selection, HBM/SRAM polynomial programming, SRAM/HBM scrambler controls, HBM/PCI/SRAM rate-limit knobs, E2E validation and counter programming, non-linear SRAM/HBM mapping tables, large security and privilege window tables for both write-address and read-address paths, hit-report registers, and RGL latency/token/bank watchdog controls. The one-file takeaway is that software can likely use the same programming sequence for both channels while swapping only the macro set.

Dependencies and integration role are the same as `ch0`: this header has no executable behavior and depends on surrounding driver code for register access semantics. It participates in the ASIC register ABI for the north-side write DMA interface, channel 1.

Primary risks are operational: selecting `CH1` macros when programming `CH0`, or mixing this north-side file with south-side equivalents. Study note: the consistent macro families make it suitable for table-driven driver code, but only if caller code keeps channel selection explicit and audited.
