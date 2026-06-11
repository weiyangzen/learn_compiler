# Research: sources/bpf-next/include/uapi/linux/vtpm_proxy.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/vtpm_proxy.h`
Purpose: ioctl ABI for creating proxy TPM devices. Important symbols are `enum vtpm_proxy_flags`, `struct vtpm_proxy_new_dev`, `VTPM_PROXY_IOC_NEW_DEV`, and vendor locality command constants. Dependencies: `linux/types.h`, `linux/ioctl.h`; integration role is userspace provisioning/control of virtual TPM proxy endpoints. Risk/study note: one ioctl both allocates and returns device identifiers/file descriptor metadata, so struct field directionality matters.
