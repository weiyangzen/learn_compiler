# Research: sources/bpf-next/drivers/cdx/controller/Makefile

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/cdx/controller/Makefile`
- Purpose: build rules for the CDX controller module.
- Important configuration: emits `cdx-controller.o` from `cdx_controller.o`, `cdx_rpmsg.o`, `mcdi.o`, and `mcdi_functions.o`.
- Dependencies: all controller logic is linked into one composite module/object.
- Integration role: packages controller probe logic, rpmsg transport, MCDI framework, and firmware command wrappers together.
- Risks: missing `mc_cdx_pcol.h`/`mcdid.h` in the object list is intentional because they are headers, but protocol and helper coupling is tight.
- Study notes: useful map of the controller stack layering: platform/controller, rpmsg transport, generic MCDI engine, then command-specific wrappers.
