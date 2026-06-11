# Research: sources/bpf-next/include/dt-bindings/clock/mpc512x-clock.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mpc512x-clock.h`
Purpose: public clock index ABI for MPC512x, covering system/root clocks, display/video, storage, USB, CAN, PSC serial/audio blocks, and clock outputs. Important symbols include `MPC512x_CLK_DUMMY`, many PSC per-port clocks, and `MPC512x_CLK_LAST_PUBLIC`.
Dependencies/integration: driver arrays can size or validate against the last public index. Risks/study notes: `LAST_PUBLIC` being `64` suggests only part of the file is intended as stable public interface despite higher-numbered constants existing.
