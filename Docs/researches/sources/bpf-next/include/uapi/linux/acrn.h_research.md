# Research: sources/bpf-next/include/uapi/linux/acrn.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/acrn.h`
- Purpose: extensive ioctl ABI for the ACRN Hypervisor Service Module (`/dev/acrn_hsm`).
- Important symbols/configuration: I/O request model (`acrn_mmio_request`, `acrn_pio_request`, `acrn_pci_request`, `acrn_io_request`, request states/types), VM lifecycle structs (`acrn_vm_creation`, `acrn_vcpu_regs`, memory maps, passthrough devices, virtual devices), MSI/irqfd/ioeventfd helpers, and the large set of `ACRN_IOCTL_*` commands.
- Dependencies/integration: integrates userspace VM management with hypervisor-facing structures; uses little-endian fields in guest register snapshots and packed/aligned structs for direct hypervisor consumption.
- Risks: many structs are passed “directly to hypervisor,” so layout/endianness/alignment are strict ABI; `acrn_io_request` state transitions require atomicity/barriers; unions and fixed-size buffers make partial initialization bugs likely.
- Study notes: break the file into three planes: I/O emulation ring, VM/register/memory control, and passthrough/notification/eventfd plumbing. The comments around `acrn_io_request` are the key behavioral contract.
