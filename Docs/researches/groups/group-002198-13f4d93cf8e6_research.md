## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_common.h`
Defines the platform-data contract shared by all SoC variants: constants, capability enums, clock/domain IDs, memory/UBWC/secure-region descriptors, and the large `struct iris_platform_data` used by probe, power, HFI, and buffer code. Important symbols are `platform_inst_fw_cap`/`platform_inst_fw_cap_type` for firmware-exposed controls, `platform_inst_caps` for per-instance limits, and `platform_clk_type`/`platform_clk_data` for abstracting named DT clocks. Integration risk is high because many subsystems assume these tables are internally consistent: missing sizes, mismatched `hfi_id`/`.set` handlers, or bad buffer/property arrays would break runtime setup without compile-time protection.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_gen1.c`
Provides Gen1 SoC platform tables for `sm8250` and `sc7280`: decoder formats, encoder/decoder firmware capability tables, ICC/BW/clock/reset/power-domain tables, trusted-zone carveout config, and exported `iris_platform_data` instances. Key configuration includes Gen1 HFI property IDs, bitrate/QP/profile/level capability ranges, preset register write at `0xB0088`, and per-SoC limits like `num_vpp_pipe`, `fwname`, and `max_core_mbps`. It integrates directly with `iris_probe.c` through DT match data; study note is that `sc7280_data` mostly reuses `sm8250` tables and overrides only selected resources, so Gen1 maintenance is table-driven but prone to subtle copy/paste drift.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_gen2.c`
Defines Gen2/3/4-ish platform data for `sm8550`, `sm8650`, `sm8750`, and `qcs8300`, plus the larger Gen2 capability model including AV1 decode and richer encoder controls. Important pieces are `inst_fw_cap_sm8550_dec/enc`, UBWC config, input/output property subscription arrays, and the exported platform records selecting different `vpu_ops`, buffer-size callbacks, reset tables, firmware names, and pipe counts. Integration role is central: these tables drive probe-time resource binding, per-instance control exposure, HFI property programming, and internal buffer requirements; main risks are duplicated structures with small deltas and capabilities with no `.set` handler or only partially wired semantics.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_qcs8300.h`
Adds a single `platform_inst_cap_qcs8300` override used by `qcs8300_data` in `iris_platform_gen2.c`. It narrows max frame size to 4096x4096 and adjusts firmware cycle estimates versus `sm8550`. Low complexity, but because it is `static` data in a header, inclusion discipline matters and silent divergence from the main platform tables is easy.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_sc7280.h`
Holds SC7280-specific decode bandwidth, OPP power-domain names, and clock tables consumed by `sc7280_data`. Key symbols are `sc7280_bw_table_dec`, `sc7280_clk_table`, and `sc7280_opp_clk_table`, which must match DT clock/reset/domain names. Integration is purely declarative; study note is that resource naming differences from SM8250 are isolated here, so runtime failures would likely surface as missing clock/domain lookups rather than logic bugs.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_sm8650.h`
Supplies SM8650-specific reset name arrays: `sm8650_clk_reset_table` and `sm8650_controller_reset_table`. These are consumed by `sm8650_data` and later by reset bulk acquisition in probe. Risk is mostly DT-name coupling; a bad reset name breaks controller or hardware power sequencing later in `iris_vpu3x.c`.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_sm8750.h`
Defines SM8750-specific reset and clock metadata, including extra AXI/freerun clocks absent on older parts. `sm8750_clk_table` maps abstract `platform_clk_type` values to DT names used by `iris_prepare_enable_clock()`, enabling the `iris_vpu35_ops` path to request additional clocks. Integration importance is high for bring-up; mismatch between table contents and `iris_vpu3x.c`/`iris_vpu4x.c` expectations would fail hardware power transitions.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_power.c`
Implements runtime session-driven scaling for DDR interconnect and OPP clock rate. `iris_calc_bw()` estimates decoder bandwidth from input resolution/FPS against the platform `bw_tbl_dec`; `iris_scale_clocks()` and `iris_set_clocks()` aggregate per-instance minimum frequency using `vpu_ops->calc_freq()`. Integration role is on stream start and queued-buffer paths; visible risks are that bandwidth logic is decoder-table based even for encoder sessions, FPS is hard-coded to `DEFAULT_FPS` in ICC voting, and aggregate sums assume per-instance `max_input_data_size` and `min_freq` remain current.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_power.h`
Small public header exposing `iris_scale_power(struct iris_inst *inst)`. It exists so stream/buffer paths can trigger runtime PM, clock scaling, and interconnect voting without pulling in implementation details. No logic risk here beyond the importance of the side effects it hides.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_probe.c`
Owns driver probe/remove, resource acquisition, V4L2 device registration, runtime/system PM hooks, and DT-to-platform-data binding. Important flow: allocate `iris_core`, map registers/IRQ, fetch `iris_platform_data`, install HFI ops, init ICC/domains/clocks/resets, register decoder and encoder video nodes, set DMA mask, and enable autosuspended runtime PM. Integration role is top-level orchestration; study notes are that SoC specialization is almost entirely delegated to platform data, and a likely bug exists in `iris_remove()` calling `video_unregister_device(core->vdev_enc)` even if encoder registration failed during probe cleanup paths.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_resources.c`
Implements low-level resource helpers for ICC bandwidth voting, OPP rate selection, power-domain enable/disable, and named clock enable/disable via the platform clock tables. `iris_set_icc_bw()` clamps to per-path min/max and suppresses small changes with `BW_THRESHOLD`; `iris_get_clk_by_type()` resolves abstract clock IDs into the bulk-acquired DT clock list. This file is a glue layer used by probe and VPU power code; key risk is string-based matching of `"video-mem"` and clock IDs, which makes configuration mistakes runtime-only.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_resources.h`
Declares the resource helper API used across probe and VPU power-management code. The header exposes abstract clock-type operations rather than DT names, reinforcing the platform table abstraction. No notable standalone risk.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_state.c`
Implements instance state and sub-state transition validation for streaming lifecycle, DRC, drain, and pause handling. Key functions are `iris_inst_change_state()`, `iris_inst_change_sub_state()`, `iris_inst_state_change_streamon/streamoff()`, and `iris_allow_cmd()` for gating V4L2 START/STOP commands. Integration is broad across decode/encode stream control; visible risk is the debug log in `iris_inst_change_state()` prints the updated state as both “from” and “to” because `inst->state` is overwritten before logging.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_state.h`
Defines the core and instance state machines, sub-state bitmask meanings, and public state helper prototypes. The ASCII diagrams are useful study material because they document intended legal transitions more clearly than call sites do. This header is semantically important: many runtime checks in `iris_vb2.c`, `iris_vdec.c`, `iris_venc.c`, and `iris_vidc.c` rely on these enums/bit flags matching firmware event sequencing.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_utils.c`
Contains generic helpers for macroblock calculations, split-mode detection, buffer completion, session-response waiting, session lookup, and aggregate per-core capacity checks. Important functions are `iris_wait_for_session_response()` which temporarily drops `inst->lock` around completion waits, and `iris_check_core_mbpf()` / `iris_check_core_mbps()` which enforce global platform limits across active instances. Risks include timeout pushing the instance into `IRIS_INST_ERROR`, and aggregate checks depending on current per-instance format/rate fields being updated before admission decisions.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_utils.h`
Declares utility helpers and a few small metadata/descriptor structs used by HFI or buffer paths. Important macro is `NUM_MBS_PER_FRAME(height, width)`, which is reused in capability checks and VPU frequency logic. Integration role is broad but simple; it mainly centralizes shared calculations and type conversions.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vb2.c`
Implements VB2 queue lifecycle: session admission, queue setup, stream start/stop, buffer validation, and queueing into decode/encode-specific paths. Important behavior includes lazy `session_open()` on first `queue_setup`, power scaling on `start_streaming()` and `qbuf()`, deferred buffer handling before streaming, and synthetic LAST/EOS injection when DRC or drain completes. Integration is the bridge between V4L2 mem2mem and the firmware/session layer; risks include ignored return value from `iris_scale_power(inst)` in `start_streaming()`, state forced to `ERROR` on many path failures, and session-support checks relying on the instance already being linked in the core list.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vb2.h`
Header for the VB2 callback set exported to `iris_vidc.c`. It is purely connective but important because the file operations and mem2mem queue init depend on this exact function surface. No additional logic.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vdec.c`
Implements decoder instance initialization, format enumeration/try/set, event subscription, source-change signaling, stream-on sequences, qbuf handling, and decoder START/STOP commands. Key symbols are the supported input/output format tables, default format initialization, `iris_vdec_streamon_input/output()` internal-buffer setup flow, and drain/DRC resume logic in `iris_vdec_start_cmd()`. Integration role is the decoder-specific half of the mem2mem API; study risks are unchecked `kzalloc_obj()` results in `iris_vdec_inst_init()`, capture format being derived from input before real bitstream parsing, and many operations assuming helper functions from unseen files succeed atomically.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vdec.h`
Declares the decoder-facing API used by `iris_vidc.c` and `iris_vb2.c`. It cleanly splits generic V4L2 dispatch from decoder-specific logic. No standalone risk, but the breadth of functions shows how much of decoder behavior is implemented outside the shared ioctl layer.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_venc.c`
Implements encoder instance defaults, format enumeration/negotiation, crop/selection, frame-rate and operating-rate control, stream-on sequences, qbuf handling, and encoder drain START/STOP commands. Important behavior includes separate raw-input and coded-output format models, scaling detection via mismatched input/output sizes, per-session `frame_rate` vs `operating_rate`, and post-change capacity revalidation through `iris_check_core_mbpf()` / `iris_check_core_mbps()`. Integration role is the encoder-specific side of the driver; visible risks are loose coupling between crop/output size updates and buffer sizing, some format logic using codec-specific alignment assumptions, and `iris_scale_power()` return value again ignored on qbuf/stop paths.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_venc.h`
Header exposing encoder-specific operations to the common V4L2 layer. It highlights that encoder supports extra controls absent in decode, notably selection and stream parameter APIs. No logic beyond interface definition.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vidc.c`
Provides the V4L2 mem2mem front-end: open/close, queue initialization, ioctl dispatch, session bookkeeping, and assembly of file operations / VB2 ops / ioctl ops into the core object. Important flow includes `iris_open()` doing runtime PM + `iris_core_init()`, allocating an instance through platform `get_instance()`, initializing mem2mem queues, then calling `iris_vdec_inst_init()` or `iris_venc_inst_init()` before linking the session. Integration role is central user-kernel API glue; study risks include `iris_add_session()` silently not adding when max sessions is reached while `open()` still succeeds, decoder-oriented internal-buffer leak checks used for both domains, and the empty `device_run()` meaning actual scheduling is firmware-driven rather than mem2mem-driven.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vidc.h`
Small header exporting `iris_init_ops()`, `iris_open()`, and `iris_close()`. It marks `iris_vidc.c` as the boundary between platform core bring-up and the V4L2 user-facing layer. No standalone issues.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu2.c`
Defines Gen1/Gen2-style `iris_vpu2_ops` and its frequency model. `iris_vpu2_calc_freq()` estimates required clock from macroblocks/sec, VPP cycles, VSP cycles, and input data size, then returns the worse of the two paths. Integration is through `platform_data->vpu_ops`; risk is that the formula is fixed to `DEFAULT_FPS` and static cycle constants, so correctness depends entirely on platform caps and external rate scaling compensating elsewhere.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu3x.c`
Implements power sequencing variants for VPU3x/33/35 hardware and exports `iris_vpu3_ops`, `iris_vpu33_ops`, and `iris_vpu35_ops`. Important logic covers hardware-idle polling, NoC low-power handshakes, reset toggling, controller power-off sequencing, freerun-clock usage on newer parts, and delegation to common helpers for domain/clock control. This is hardware-bringup-critical code; risks are timeout-heavy error paths that often proceed to forced shutdown anyway, strong dependence on platform tables for reset names/clock presence, and substantial SoC-specific sequencing encoded imperatively rather than table-driven.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu4x.c`
Implements newer multi-domain VPU4x/APV power control, including genpd hardware-mode switching, per-domain enable/disable based on efuse-disabling of VPP/APV blocks, and line/reset sequences for hardware and APV bridges. Key symbols are efuse disable bits, `iris_vpu4x_genpd_set_hwmode()`, hardware/APV power helpers, and exported `iris_vpu4x_ops`. Integration role is to support platforms with split hardware power domains and extra clocks; main risks are complex rollback paths across several optional domains and heavy reliance on register/efuse semantics not validated in this file.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu_buffer.c`
Implements almost all internal buffer size/count calculations for decode and encode across multiple codecs and hardware generations. Important symbols are the many `hfi_buffer_*`/`size_*` helpers, per-generation dispatchers `iris_vpu_buf_size()`, `iris_vpu33_buf_size()`, `iris_vpu4x_buf_size()`, and count logic in `iris_vpu_buf_count()` / `output_min_count()`. This file integrates directly with instance init, stream-on, and platform data buffer-size callbacks; study risks are very high because formulas are opaque, numerically dense, and copied across generations, so mistakes would surface as firmware/hardware memory corruption, under-allocation, or hidden over-allocation rather than obvious control-path failures.
