# Research: sources/bpf-next/drivers/bus/fsl-mc/fsl-mc-private.h

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/fsl-mc/fsl-mc-private.h`
- Purpose: private ABI for the fsl-mc bus implementation. It defines MC/DPRC/DPMCP command encodings, response/request layouts, bus-private structs, resource-pool structures, UAPI helpers, and internal function prototypes.
- Important symbols: command macros (`DPMNG_CMDID_GET_VERSION`, `DPRC_CMDID_*`, `OBJ_CMDID_*`), on-wire structs like `dprc_rsp_get_obj_region`, bus structs `fsl_mc_bus`, `fsl_mc_resource_pool`, `fsl_mc_uapi`, and helpers such as `fsl_mc_device_add()`, `fsl_create_mc_io()`, `fsl_mc_find_msi_domain()`.
- Dependencies/integration: includes public `<linux/fsl/mc.h>` types and extends them with firmware wire formats and bus internals used across all `drivers/bus/fsl-mc/*` units.
- Risks/study notes: this file is both protocol description and internal API surface. The packed wire-layout structs are binary-tooling relevant: any field/endianness mismatch would break firmware communication. Minimal supported API versions (`DPRC_MIN_VER_*`, `DPMCP_MIN_VER_*`) are central compatibility gates.
