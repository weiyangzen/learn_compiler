# Research: sources/bpf-next/fs/fuse/Makefile

Source group: `group-003585-c4b01aee67b0`
Grouped report: `Docs/researches/groups/group-003585-c4b01aee67b0_research.md`

## `sources/bpf-next/fs/fuse/Makefile`
- **Purpose:** Defines FUSE-related object composition for the kernel build.
- **Important symbols/configuration:** `obj-$(CONFIG_FUSE_FS) += fuse.o`, `obj-$(CONFIG_CUSE) += cuse.o`, `obj-$(CONFIG_VIRTIO_FS) += virtiofs.o`; feature-gated additions include `dax.o`, `passthrough.o`, `backing.o`, `sysctl.o`, and `dev_uring.o`.
- **Dependencies/config:** `ccflags-y = -I$(src)` ensures trace event headers resolve locally. `trace.o` is deliberately first in `fuse-y`.
- **Integration role:** Encodes the link-time shape of the FUSE subsystem and its optional transports/features.
- **Risks:** Ordering note on `trace.o` implies earlier detection of ftrace issues; optional objects materially alter available ioctl/transport/DAX behavior.
- **Study notes:** Use this file as the index for the subsystem: it shows which compilation units are core versus feature-specific.
