# Research: sources/bpf-next/drivers/net/can/usb/etas_es58x/Makefile

Source group: `group-002361-a2a0c5171c9c`
Grouped report: `Docs/researches/groups/group-002361-a2a0c5171c9c_research.md`

## `sources/bpf-next/drivers/net/can/usb/etas_es58x/Makefile`
- Purpose: Kbuild aggregation point for the ETAS ES58X driver.
- Important symbols/config: `obj-$(CONFIG_CAN_ETAS_ES58X) += etas_es58x.o` and composite object list `es58x_core.o es58x_devlink.o es581_4.o es58x_fd.o`.
- Dependencies: ties build output to `CONFIG_CAN_ETAS_ES58X`; object composition shows one shared core plus model-specific protocol backends and devlink reporting.
- Integration role: clarifies architecture split: transport/core logic in `es58x_core.c`, product metadata in `es58x_devlink.c`, classical ES581.4 protocol in `es581_4.c`, FD-family protocol in `es58x_fd.c`.
- Risks: none in logic, but the object list is ABI-relevant because it determines which protocol backends are linked into the module.
- Study notes: read this first to understand that `etas_es58x.o` is intentionally multi-variant rather than one file per USB product.
