# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/ioctls.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/ioctls.h`
Purpose: PowerPC terminal/file ioctl number catalog, including tty, serial, pty, RS485, ISO7816, and modem bits. Dependencies/integration: layered on the PowerPC ioctl encoding; risk/study note: this is direct user ABI, and a few values are literal hex constants rather than generated macros for compatibility.
