# Research: sources/bpf-next/drivers/usb/gadget/Makefile

Source group: `group-003413-625e614ba5b2`
Grouped report: `Docs/researches/groups/group-003413-625e614ba5b2_research.md`

## `sources/bpf-next/drivers/usb/gadget/Makefile`

- Purpose: gadget-framework build glue. It sets debug compile flags for the subtree, builds `libcomposite`, and recurses into UDC/function/legacy gadget subdirectories.
- Important symbols/configuration:
  - `subdir-ccflags-$(CONFIG_USB_GADGET_DEBUG) := -DDEBUG`
  - `subdir-ccflags-$(CONFIG_USB_GADGET_VERBOSE) += -DVERBOSE_DEBUG`
  - `obj-$(CONFIG_USB_LIBCOMPOSITE) += libcomposite.o`
  - `obj-$(CONFIG_USB_GADGET) += udc/ function/ legacy/`
- Dependencies/integration:
  - This is the build-time entry point for gadget-side sources; FOTG210 UDC is not wired directly here, implying it is selected from the `udc/` subdirectory makefiles.
- Risks:
  - Debug flags apply subtree-wide, so turning them on changes logging and potentially timing across all gadget drivers under this directory.
- Study notes:
  - Useful mainly for understanding compile-time visibility: this file confirms that the visible UDC driver belongs to the generic gadget controller subtree rather than a standalone build path.
