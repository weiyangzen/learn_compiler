# Research: sources/bpf-next/drivers/gpu/drm/tegra/vic.c

Source group: `group-001811-7d7ea9cedbe5`
Grouped report: `Docs/researches/groups/group-001811-7d7ea9cedbe5_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/vic.c`
- Purpose: Tegra VIC DRM client driver, handling firmware loading/boot, runtime PM, host1x client registration, stream-ID setup, and submission hooks for the video image compositor engine.
- Important symbols:
  - Data/config: `struct vic`, `struct vic_config`, per-SoC `vic_t*_*config`.
  - Firmware/boot: `vic_load_firmware()`, `vic_boot()`.
  - Host1x lifecycle: `vic_init()`, `vic_exit()`, `vic_probe()`, `vic_remove()`.
  - PM: `vic_runtime_resume()`, `vic_runtime_suspend()`.
  - Client ops: `vic_open_channel()`, `vic_can_use_memory_ctx()`, `vic_ops`.
- Dependencies: host1x channel/syncpoint/IOMMU APIs, Tegra DRM client registration, Falcon firmware helpers, DMA APIs, reset/clk/runtime PM, register constants from `vic.h`.
- Integration role:
  - Registers VIC as a Tegra DRM submit-capable engine (`submit = tegra_drm_submit`).
  - Decides whether per-context memory isolation is usable based on firmware generation and SID support.
  - Programs stream IDs so firmware and job buffers address the correct IOMMU context.
- Risks:
  - Context isolation is firmware-sensitive; old firmware using FCE via `STREAMID0` disables isolation.
  - `vic_load_firmware()` sets `vic->falcon.firmware.virt/iova` before `falcon_load_firmware()` succeeds, but on cleanup frees memory without visibly clearing those fields; later calls could falsely think firmware is loaded.
  - Runtime resume depends on firmware availability and boot sequencing; failures fall back to reset+clock teardown.
- Study notes:
  - `supports_sid` is the key per-SoC capability bit.
  - There are two firmware allocation paths: coherent DMA if no IOMMU group, shared-domain allocation otherwise.
