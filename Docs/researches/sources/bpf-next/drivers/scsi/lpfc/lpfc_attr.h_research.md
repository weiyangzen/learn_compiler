# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_attr.h

Source group: `group-003220-08a84bf67d98`
Grouped report: `Docs/researches/groups/group-003220-08a84bf67d98_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_attr.h`

- **Purpose:** Small macro header that defines the code-generation pattern for `lpfc` module parameters and sysfs attributes. It abstracts common combinations of module parameter declaration, description, init/show/set/store helpers, and `DEVICE_ATTR` registration.

- **Important symbols:** `LPFC_ATTR`, `LPFC_ATTR_R`, `LPFC_ATTR_RW`, `LPFC_BBCR_ATTR_RW`, `LPFC_ATTR_HEX_R/RW`, and the parallel `LPFC_VPORT_*` forms. These macros expand into `static uint lpfc_<name>`, `module_param(...)`, `MODULE_PARM_DESC(...)`, and calls to the helper macros defined in `lpfc_attr.c` such as `lpfc_param_init`, `lpfc_param_show`, `lpfc_param_store`, `lpfc_vport_param_set`, etc.

- **Dependencies visible here:** This header assumes the including translation unit already defines the helper macro families (`lpfc_param_*`, `lpfc_vport_param_*`) and has access to kernel macros like `module_param`, `MODULE_PARM_DESC`, `DEVICE_ATTR`, `S_IRUGO`, and `S_IWUSR`. It is therefore tightly bound to `lpfc_attr.c` rather than standalone.

- **Integration role:** It is the declarative layer for the driver’s configuration ABI. In `lpfc_attr.c`, nearly all parameter declarations use these macros, so this header effectively standardizes how user-visible tunables are surfaced and validated.

- **Risks and sharp edges:** Because these are textual macros, their behavior is only as correct as the helper macros they invoke; subtle differences in permissions and generated functions are easy to miss during review. The macros also hard-code legacy permission constants (`S_IRUGO`) and generate storage symbols in the global namespace (`lpfc_<name>`), so naming collisions and refactoring friction are real concerns.

- **Study notes:** Treat this file as the schema for the rest of `lpfc_attr.c`. To understand any `LPFC_ATTR*` call in the C file, expand it mentally into four pieces: module parameter storage, module parameter metadata, init/show/set/store helpers, and the actual sysfs attribute object.
