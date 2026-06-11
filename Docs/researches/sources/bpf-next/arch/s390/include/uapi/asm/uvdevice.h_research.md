# Research: sources/bpf-next/arch/s390/include/uapi/asm/uvdevice.h

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/include/uapi/asm/uvdevice.h`
- UAPI for the s390 Ultravisor userspace device: defines the generic ioctl control block (`struct uvio_ioctl_cb`), attestation payload (`struct uvio_attest`), supported-call bitmap reporting (`struct uvio_uvdev_info`), size caps, device name/type, ioctl numbers, and per-call support-bit macros.
- ABI-sensitive details are fixed-width/padded structs and `_IOWR` ioctl encoding around `struct uvio_ioctl_cb`; userspace passes secondary buffers indirectly through `argument_addr`. Visible risk: `UVIO_SUPP_UDEV_INFO` references `UVIO_IOCTL_UDEV_INFO_NR`, but the enum defines `UVIO_IOCTL_UVDEV_INFO_NR`, which would break that macro unless another alias exists elsewhere.
