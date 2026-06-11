# Research: sources/bpf-next/arch/s390/include/uapi/asm/vmcp.h

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/include/uapi/asm/vmcp.h`
- UAPI for the z/VM CP command character device backed by diagnose 0x8; exports three ioctls for return code, response buffer sizing, and result size (`VMCP_GETCODE`, `VMCP_SETBUF`, `VMCP_GETSIZE`).
- Depends on `<linux/ioctl.h>` only; study this together with the in-kernel CP command implementation because the header defines the user contract while the execution path lives elsewhere.
