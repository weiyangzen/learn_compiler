# Research: sources/bpf-next/drivers/net/can/mscan/mscan.h

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/mscan/mscan.h`
Purpose: register map, bit definitions, platform conditionals, and private state for MSCAN. Important symbols are control/status bit macros, `struct mscan_regs`, bittiming helper macros, queue/flag constants, `struct tx_queue_entry`, and `struct mscan_priv` with clock/register/NAPI/TX state. Integration role: this header defines the hardware ABI consumed by both MSCAN source files. Risk/study note: the packed register struct and PPC-dependent reserved spacing are critical for correct MMIO access, so verify offsets before changing anything.
