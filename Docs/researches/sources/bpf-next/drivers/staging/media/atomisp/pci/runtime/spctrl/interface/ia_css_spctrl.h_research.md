# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/spctrl/interface/ia_css_spctrl.h

Source group: `group-003329-2f9517cfbf37`
Grouped report: `Docs/researches/groups/group-003329-2f9517cfbf37_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/spctrl/interface/ia_css_spctrl.h`

Purpose: public interface for loading, starting, stopping, querying, and unloading SP firmware.

- Important symbols/configuration:
  - `ia_css_spctrl_cfg` bundles firmware metadata:
    - DDR offset for data segment, DMEM addresses/sizes for data and BSS,
    - DMEM addresses of SP control/state structures,
    - SP entry point, firmware pointer/size, optional `program_name`.
  - Declares lifecycle/query APIs:
    - `get_sp_code_addr()`
    - `ia_css_spctrl_load_fw()`, `ia_css_spctrl_unload_fw()`
    - `ia_css_spctrl_start()`, `ia_css_spctrl_stop()`
    - `ia_css_spctrl_get_state()`, `ia_css_spctrl_is_idle()`
    - `sh_css_spctrl_reload_fw()`

- Dependencies:
  - `system_global.h` for platform/SP types such as `sp_ID_t`.
  - `ia_css_err.h` for error conventions.
  - `ia_css_spctrl_comm.h` for shared state enum and DMEM init structure.

- Integration role:
  - Boundary between generic runtime code and the lower-level SP control implementation in `spctrl.c`.
  - Encodes firmware layout assumptions that callers must provide correctly.

- Risks:
  - Header promises `ia_css_spctrl_stop()` but the provided implementation file does not define it.
  - Several fields are hardware-address-sensitive; bad offsets or DMEM addresses would break SP boot.
  - `program_name` is documented as simulation-only, so consumers should not assume runtime effect on hardware.

- Study notes:
  - Treat `ia_css_spctrl_cfg` as ABI-like input: field meanings are tightly coupled to firmware image layout and SP DMEM protocol.
