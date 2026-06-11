# Research: sources/bpf-next/drivers/gpu/drm/radeon/evergreen.h

Source group: `group-001777-39394f93286a`
Grouped report: `Docs/researches/groups/group-001777-39394f93286a_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/evergreen.h`
- Purpose: private header exposing Evergreen-specific service entry points and forward declarations used by other Radeon source files.
- Important symbols/configuration:
  - Forward declarations for `struct evergreen_mc_save`, `struct evergreen_power_info`, and `struct radeon_device`.
  - Public Evergreen hooks include MC control (`evergreen_mc_stop/resume/program/init/wait_for_idle`), PCIe policy (`evergreen_fix_pci_max_read_req_size`, `evergreen_pcie_gen2_enable`, `evergreen_program_aspm`), reset/debug (`evergreen_is_display_hung`, `evergreen_print_gpu_status_regs`, `evergreen_gpu_pci_config_reset`, `evergreen_gpu_check_soft_reset`), RLC (`sumo_rlc_init/fini`, `evergreen_rlc_resume`), and `evergreen_get_number_of_dram_channels()`.
- Dependencies:
  - Minimal by design; it relies on types defined elsewhere in the Radeon driver and avoids including full structure definitions here.
- Integration role:
  - Serves as the narrow declaration surface for Evergreen-specific implementation in `evergreen.c`, keeping other compilation units decoupled from the large source file.
  - The presence of both Evergreen and Sumo-named declarations reflects that `evergreen.c` covers several related ASIC families.
- Risks:
  - Because this is only a declaration header, drift between declarations and implementation signatures would surface as build errors rather than subtle runtime bugs.
  - Opaque forward declarations mean callers must already know the lifecycle/ownership rules of structures like `evergreen_mc_save`; that context is not documented here.
- Study notes:
  - Use this header as an index of cross-file Evergreen entry points.
  - `evergreen_get_pi()` indicates there is additional power-management state in an unseen definition; this header alone does not reveal that structure layout.
