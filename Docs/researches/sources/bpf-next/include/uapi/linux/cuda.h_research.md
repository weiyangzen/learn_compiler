# Research: sources/bpf-next/include/uapi/linux/cuda.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/cuda.h`
Purpose: command ID list for talking to the Macintosh CUDA microcontroller. Important symbols: `CUDA_*` command constants such as `CUDA_GET_TIME`, `CUDA_POWERDOWN`, `CUDA_RESET_SYSTEM`, `CUDA_GET_SET_IIC`. Dependencies/integration: standalone protocol constants for low-level device communication. Risks/study notes: no structs or helpers are provided, so framing/transport semantics live elsewhere; command numbers are protocol ABI and some names imply device-global side effects.
