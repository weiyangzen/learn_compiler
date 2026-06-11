# Research: sources/bpf-next/drivers/media/usb/cx231xx/cx231xx-pcb-cfg.h

Source group: `group-002245-0c0ce6128144`
Grouped report: `Docs/researches/groups/group-002245-0c0ce6128144_research.md`

## `sources/bpf-next/drivers/media/usb/cx231xx/cx231xx-pcb-cfg.h`
- Purpose: shared constants and structure definitions for cx231xx board/PCB capability decoding, USB vendor requests, interface indexing, and scenario metadata.
- Important symbols/config: `enum VENDOR_REQUEST_TYPE` (`VRT_SET_I2C0`..`VRT_GET_EXTCID_DESC`); `enum BYTE_ENABLE_MASK`; power/speed/source macros (`SELF_POWER`, `BUS_POWER`, `SOURCE_TS_BDA`, etc.); `struct INTERFACE_INFO`, `struct CONFIG_INFO`, `struct pcb_config`; `enum INDEX_INTERFACE_INFO` and `enum INDEX_PCB_CONFIG`.
- Dependencies: Linux init/module headers plus forward declaration of `struct cx231xx`.
- Integration role: this is the common contract between the core USB register/I2C code and the PCB-scenario decoder. `VRT_*` and `ENABLE_*` are used directly in `cx231xx-core.c`; interface-index enums are used by alt-setting code.
- Risks: several names expose spec typos or legacy naming (`ENABLE_TWE_BYTE`, `USB_POWE_TYPE`); many magic masks and scenario enums assume the silicon register layout directly; the enum lists more bus-power scenarios than the visible `.c` table defines, so consumers must not assume dense coverage.
- Study notes: `struct INTERFACE_INFO` stores USB interface indices, not endpoint addresses; `SOURCE_*` values are bitflags and can be combined; `pcb_config` carries separate HS/FS layouts, which is why core code always reads through the selected config structure instead of using fixed interface numbers.
