# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_compat.h

Source group: `group-003320-21a073e288d3`
Grouped report: `Docs/researches/groups/group-003320-21a073e288d3_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_compat.h`

Purpose: compatibility-layer interface between the PCI/V4L2 driver and the underlying AtomISP CSS firmware/runtime.

Important symbols/configuration:
- Metadata buffer carrier: `struct atomisp_metadata_buf`.
- CSS lifecycle/API surface: `atomisp_css_init()/uninit()`, `atomisp_css_start()/stop()`, `atomisp_create_pipes_stream()/destroy_pipes_stream()`, `atomisp_css_update_stream()`.
- IRQ/buffer primitives: `atomisp_css_irq_translate()`, RX IRQ info helpers, queue/dequeue helpers for frame/3A/DIS/metadata buffers.
- Stream/input programming: many `atomisp_css_isys_*` and `atomisp_css_input_*` functions, plus port/bayer/format/two-ppc/DZ/online-mode configuration.
- Output/viewfinder and frame-info getters for copy/preview/capture/video pipes.
- Parameter/config getters/setters: tables, DIS/DVS, zoom, WB/OB/DP/DE/NR/EE/TNR/CTC/gamma/3A/formats, shading/morph allocation/free, raw exp-id APIs, `atomisp_css_valid_sof()`.

Dependencies:
- Includes `atomisp_compat_css20.h`, `atomisp.h`, and relies heavily on CSS types such as `ia_css_*`, `mipi_port_id`, and driver-owned AtomISP structures.

Integration role:
- This header defines the abstraction boundary that lets `atomisp_cmd.c` remain mostly policy/orchestration code while CSS-specific implementation lives elsewhere. Almost every hardware/firmware action in the command layer routes through one of these declarations.

Risks:
- The API is very large and stateful; ordering requirements are implied by naming rather than enforced by types.
- Many operations accept raw pointers to driver-managed structures and buffers, so lifetime/ownership bugs can cross the compat boundary easily.
- Hardware-generation differences are hidden behind this layer, which is convenient but makes debugging control-flow harder.

Study notes:
- When `atomisp_cmd.c` seems to “set” something, the actual firmware-facing behavior usually lives behind one of these prototypes.
- Useful mental buckets: lifecycle, buffer transport, input/isys setup, pipe output/viewfinder setup, and parameter/table management.
