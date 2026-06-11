## `sources/bpf-next/drivers/gpu/drm/scheduler/tests/mock_scheduler.c`
Purpose: test-only mock GPU backend for DRM scheduler KUnit coverage. Key symbols are `drm_mock_sched_{new,fini,advance}`, entity/job allocators, and backend ops `run_job/timedout_job/free_job/cancel_job`, built on `drm_sched`, `dma_fence`, `hrtimer`, and a locked `job_list`; integration role is to let tests drive completion either by timer or manual timeline advancement. Risks/study notes: timeout/cancel paths own both fence signaling and job cleanup, so fence refcounts, `list_del()`, and lock ordering are the critical invariants.

## `sources/bpf-next/drivers/gpu/drm/scheduler/tests/sched_tests.h`
Purpose: shared mock-scheduler ABI for the tests and backend. It defines `drm_mock_scheduler`, `drm_mock_sched_entity`, `drm_mock_sched_job`, flag bits like `DRM_MOCK_SCHED_JOB_TIMEDOUT`, inline cast helpers, submit/wait helpers, and depends on KUnit, `dma_fence`, `hrtimer`, and core `gpu_scheduler`; integration-wise it is the contract all scheduler tests use. Risks/study notes: helper behavior assumes `s_fence` exists after job init and uses KUnit assertions inside inline wait paths, so misuse can abort tests rather than return ordinary failures.

## `sources/bpf-next/drivers/gpu/drm/scheduler/tests/tests_basic.c`
Purpose: KUnit suite set for core scheduler behavior: single submit, queue/dependency stress, entity cleanup, cancel, timeout, reset-skip, priorities, scheduler reassignment, and credit limiting. Important pieces are `MOCK_TIMEOUT`, suite init/exit hooks that allocate the mock scheduler, and `KUNIT_ARRAY_PARAM` coverage over queue/dependency shapes; integration role is broad black-box validation of `drm_sched` using the mock backend. Risks/study notes: several cases are intentionally timing-sensitive (`usleep_range`, timeout waits), so failures likely point to scheduler races or ordering bugs rather than pure arithmetic issues.

## `sources/bpf-next/drivers/gpu/drm/sitronix/Kconfig`
Purpose: configuration surface for Sitronix DRM drivers. It splits reusable ST7571 core from I2C/SPI transports and separately exposes ST7586, ST7735R, and ST7920, selecting helpers like KMS, GEM SHMEM/DMA, MIPI DBI, and REGMAP; integration role is defining build/runtime feature combinations and module names. Risks/study notes: dependency differences matter materially, especially `MMU` for the shmem-based drivers and the transport/core split for ST7571 namespace exports.

## `sources/bpf-next/drivers/gpu/drm/sitronix/Makefile`
Purpose: object-to-Kconfig mapping for Sitronix drivers. It shows ST7571 core built independently from `st7571-i2c`/`st7571-spi`, while ST7586/ST7735R/ST7920 are standalone modules; integration role is confirming the layering implied by Kconfig. Study note: the transport modules depend on exported symbols from the core module.

## `sources/bpf-next/drivers/gpu/drm/sitronix/st7571-i2c.c`
Purpose: I2C transport wrapper for the ST7571 core. Important symbols are `st7571_i2c_transport`, custom regmap bus callbacks, optional `I2C_M_IGNORE_NAK` handling, OF/I2C ID tables, and `st7571_probe/remove`; dependencies are I2C, regmap, and `st7571.h`, and the integration role is adapting command/data writes onto an ACK-quirky bus. Risks/study notes: write success is effectively treated as “not negative”, so partial/odd transfer semantics are not strongly distinguished, and the second probe failure path reuses a generic regmap error string.

## `sources/bpf-next/drivers/gpu/drm/sitronix/st7571-spi.c`
Purpose: minimal SPI transport for the shared ST7571 core. Key pieces are `devm_regmap_init_spi`, OF/SPI match tables, and the call-through to `st7571_probe/remove`; dependencies are SPI, regmap, and exported core symbols from `st7571.h`. Study note: almost all controller logic lives in the core, so this file is mainly about correct match-data selection and module wiring.

## `sources/bpf-next/drivers/gpu/drm/sitronix/st7571.c`
Purpose: reusable DRM core for ST7567/ST7571 LCD controllers, including DT parsing, panel-specific init sequences, framebuffer conversion (`XRGB8888`, `R1`, `R2`), atomic plane/CRTC/encoder/connector setup, and exported `st7571_probe/remove`. Important symbols include command encoders, `st7571_panel_format`, `st7567_config`, `st7571_config`, and the `prepare_buffer`/`update_rect` paths; dependencies span regmap, GPIO reset, display-timing parsing, and DRM shmem helpers, and the integration role is the common implementation used by both I2C and SPI frontends. Risks/study notes: `st7571_fb_clear_screen()` appears to size the clear loop as `ncols * nlines * bpp` without `/8`, most low-level writes ignore return codes, and damage flushes still fall back to one-byte writes because multi-write behavior is unresolved.

## `sources/bpf-next/drivers/gpu/drm/sitronix/st7571.h`
Purpose: shared ST7571 core ABI. It defines `st7571_device`, panel constraint/data/format descriptors, color mode enum, exported panel configs, and probe/remove prototypes; integration role is binding transport drivers to the reusable DRM core while keeping per-panel behavior pluggable. Study note: `pformat` is the central switch for accepted DRM formats, grayscale mode, and update logic.

## `sources/bpf-next/drivers/gpu/drm/sitronix/st7586.c`
Purpose: standalone SPI/MIPI-DBI DRM driver for ST7586 grayscale panels such as the EV3 LCD. Important symbols are the controller init sequence, `st7586_xrgb8888_to_gray332()` pixel repacker, `st7586_fb_dirty()`, and the full plane/CRTC/connector setup; dependencies are SPI, GPIO, MIPI DBI, and DMA GEM helpers, and the integration role is a self-contained tiny-panel pipeline. Risks/study notes: the pixel packing is unusual enough to warrant focused review, damage flushes still repack CPU-side every update, and buffer sizing is non-obvious because the controller stores 3 pixels per byte.

## `sources/bpf-next/drivers/gpu/drm/sitronix/st7735r.c`
Purpose: standalone SPI/MIPI-DBI DRM driver for ST7715R/ST7735R displays. Key symbols are per-panel configs (`jd_t18003_t01_cfg`, `rh128128t_cfg`), the panel init command sequence, rotation/address-mode handling, and standard MIPI-DBI plane/CRTC/connector setup; dependencies are SPI, GPIO, backlight, and DMA GEM helpers. Integration role is a fixed-function tiny DRM driver with panel-specific offsets and RGB/BGR behavior encoded in match data; main study note is that correctness depends heavily on matching the right panel descriptor.

## `sources/bpf-next/drivers/gpu/drm/sitronix/st7920.c`
Purpose: shmem-based DRM driver for ST7920 SPI LCDs with custom serialized command/data framing and fixed 128x64 monochrome modesetting. Important symbols are `st7920_spi_write()`, GDRAM address/data encoders, custom plane/CRTC state objects, and the XRGB8888-to-mono blit/update path; dependencies include SPI, optional reset GPIO, and DRM shadow-plane/shmem helpers, and the integration role is a dedicated controller driver rather than a reusable core. Risks/study notes: `st7920_update_rect()` ignores the damage rect and rewrites the whole screen, `st7920_crtc_atomic_disable()` does not check `drm_dev_enter()`, and the initialized regmap is effectively unused.

## `sources/bpf-next/drivers/gpu/drm/solomon/Kconfig`
Purpose: configuration surface for Solomon/SINO WEALTH OLED DRM support. It splits `DRM_SSD130X` core logic from I2C/SPI transports and selects backlight, shmem, KMS, and bus-specific regmap helpers; integration role mirrors the ST7571 core/transport architecture. Study note: module namespace/export compatibility is part of the public contract here.

## `sources/bpf-next/drivers/gpu/drm/solomon/Makefile`
Purpose: build mapping for `ssd130x.o` and its transport modules. Integration-wise it confirms that the core controller logic is shared across buses, while I2C/SPI only contribute frontends. Risk is mainly linkage/export correctness.

## `sources/bpf-next/drivers/gpu/drm/solomon/ssd130x-i2c.c`
Purpose: I2C transport glue for the SSD130X core. Important symbols are the OF match table to `ssd130x_variants`, `devm_regmap_init_i2c`, and pass-through `ssd130x_probe/remove/shutdown`; dependencies are I2C, regmap, and `ssd130x.h`, and the integration role is thin binding. Study note: deprecated compatible strings are preserved, so DT ABI compatibility is explicit.

## `sources/bpf-next/drivers/gpu/drm/solomon/ssd130x-spi.c`
Purpose: SPI transport glue for the SSD130X core. Key pieces are `ssd130x_spi_transport`, the custom regmap write callback that flips `dc` based on `SSD13XX_COMMAND` vs `SSD13XX_DATA`, and SPI/OF/variant matching; dependencies are SPI, GPIO, regmap, and the shared core API. Risks/study notes: the transport assumes the core always prefixes control bytes correctly and offers no real read path beyond `-EOPNOTSUPP`.

## `sources/bpf-next/drivers/gpu/drm/solomon/ssd130x.c`
Purpose: large reusable DRM core for SSD130x/132x/133x OLED families, covering variant defaults, property parsing, regulator/PWM/reset/backlight control, family-specific init sequences, atomic update/clear paths, format conversion, and exported `probe/remove/shutdown`. Important symbols include `ssd130x_variants`, `ssd130x_init/ssd132x_init/ssd133x_init`, family-specific plane helper tables, and update helpers for mono, gray, and RGB332 output; dependencies span regmap, regulators, PWM, GPIO, backlight, and DRM shmem/shadow-plane helpers, and the integration role is the behavior engine used by both I2C and SPI frontends. Visible risks: `ssd130x_power_off()` unconditionally disables/puts `pwm`, which is unsafe for non-PWM variants, and several update paths ignore low-level write return values.

## `sources/bpf-next/drivers/gpu/drm/solomon/ssd130x.h`
Purpose: exported SSD130X core header. It defines family and variant enums, per-variant defaults in `ssd130x_deviceinfo`, the runtime `ssd130x_device`, control-byte constants, and probe/remove/shutdown declarations; integration role is the ABI between transport frontends and the multi-family core. Study note: the cached address-range fields and mode flags in `ssd130x_device` directly shape command emission in `ssd130x.c`.

## `sources/bpf-next/drivers/gpu/drm/sprd/Kconfig`
Purpose: enable the Unisoc/Spreadtrum DRM stack. It pulls in GEM DMA, KMS helper, MIPI DSI, and videomode helpers behind `ARCH_SPRD || COMPILE_TEST`; integration role is top-level SoC display enablement rather than a panel driver. Study note: this is a componentized subsystem, not a single monolithic display block.

## `sources/bpf-next/drivers/gpu/drm/sprd/Makefile`
Purpose: link the Sprd DRM master, DPU, DSI host, and PHY PLL logic into one `sprd-drm` module. Integration note: `megacores_pll.o` is part of the same internal stack rather than a separate driver. Risk is mostly that all sub-blocks are tightly version-coupled through private headers.

## `sources/bpf-next/drivers/gpu/drm/sprd/megacores_pll.c`
Purpose: D-PHY PLL/timing calculator and register programmer for the Sprd DSI path. Important symbols are `dphy_calc_pll_param()`, `dphy_set_pll_reg()`, `dphy_pll_config()`, and `dphy_timing_config()`, all operating on `dsi_context->pll` and a regmap-backed test interface; dependencies are `sprd_dsi.h`, regmap, and the panel HS rate. Risks/study notes: constants are clearly SoC-specific, validation is thin beyond band checks, and there is no readback-based confirmation that programmed values match hardware state.

## `sources/bpf-next/drivers/gpu/drm/sprd/sprd_dpu.c`
Purpose: Unisoc display controller implementation providing planes, CRTC, register programming, interrupt handling, and component binding. Important symbols are the register map/bit definitions, format/rotation/blend translation helpers, `sprd_dpu_layer()`, flip/run/stop sequencing, and the ISR-backed waitqueue flow; dependencies are DMA GEM objects, OF graph/component helpers, videomode conversion, and the DSI encoder side, and the integration role is the KMS engine that feeds DPI/eDPI output. Risks/study notes: wait helpers can mark the DPU stopped even after timeout, several callers ignore timeout return values, and hardware layer selection is tied directly to immutable `zpos`.

## `sources/bpf-next/drivers/gpu/drm/sprd/sprd_dpu.h`
Purpose: internal DPU ABI. It defines `dpu_context`, `sprd_dpu`, interface-type enums, register helpers like `dpu_reg_set()` and `layer_reg_wr()`, and `sprd_dpu_run/stop()` prototypes; integration role is shared state/control between DPU code and the broader Sprd DRM stack. Study note: the waitqueue/event flags here are the state machine foundation for update/stop synchronization.

## `sources/bpf-next/drivers/gpu/drm/sprd/sprd_drm.c`
Purpose: top-level Sprd DRM master driver. Important symbols are `sprd_drm_bind/unbind`, mode-config initialization, component binding, vblank setup, KMS poll init, and the platform-driver init/exit tables that register master plus subdrivers; dependencies are the Linux component framework, DMA GEM DRM helpers, OF component probing, and the exported DPU/DSI drivers. Integration role is to assemble the SoC display subsystem into a DRM device; main study point is lifecycle ordering across bind, register, poll, shutdown, and unbind.

## `sources/bpf-next/drivers/gpu/drm/sprd/sprd_drm.h`
Purpose: minimal shared header for the Sprd DRM master. It only defines `struct sprd_drm` and extern declarations for the DPU and DSI platform drivers; integration role is lightweight cross-file plumbing. Study note: most functional state lives in component-specific headers instead.

## `sources/bpf-next/drivers/gpu/drm/sprd/sprd_dsi.c`
Purpose: Unisoc MIPI DSI host/encoder implementation, including register access helpers, PHY test-interface regmap emulation, video/cmd packet building, D-PHY init/fini, panel bridge attachment, and MIPI host ops. Important symbols are `sprd_dsi_{init,fini}`, `sprd_dsi_{dpi_video,edpi_video}`, `sprd_dsi_{wr_pkt,rd_pkt}`, encoder enable/disable, and host attach/transfer; dependencies include the DPU, PLL helper, MIPI DSI host/bridge framework, OF graph, and downstream DSI device parameters, and the integration role is the display link between KMS and the panel bridge. Visible risks: `sprd_dsi_context_init()` sets `ctx->enabled = true`, which makes first-time enable look already initialized, and the continuous-clock path appears to write `RF_PHY_CLK_EN` bits into `PHY_CLK_LANE_LP_CTRL`, which merits close review.

## `sources/bpf-next/drivers/gpu/drm/sprd/sprd_dsi.h`
Purpose: internal DSI/PHY ABI. It defines work/burst/color enums, PLL timing enums, `dphy_pll`, `dsi_context`, `sprd_dsi`, the `encoder_to_dsi()` helper, and exported PLL/timing function prototypes; integration role is the private contract between `sprd_dsi.c`, `megacores_pll.c`, and the rest of the Sprd stack. Study note: `dsi_context` mixes static policy flags and live hardware state, so it should be read alongside the enable/init paths.

## `sources/bpf-next/drivers/gpu/drm/sti/Kconfig`
Purpose: enable the STMicroelectronics stiH4xx DRM subsystem. It selects reset control, KMS, GEM DMA, panel, firmware, and optional HDMI audio codec support; integration role is a broader SoC graphics stack rather than the isolated AWG helper. Study note: conditional audio selection means display enablement can also affect sound-related build composition.

## `sources/bpf-next/drivers/gpu/drm/sti/Makefile`
Purpose: build aggregation for the STI DRM subsystem. It links many display/compositor/output blocks, with `sti_awg_utils.o` as one helper among them; integration role is showing that AWG code generation feeds a larger hardware pipeline. Risk is low here beyond keeping the multi-object module coherent.

## `sources/bpf-next/drivers/gpu/drm/sti/sti_awg_utils.c`
Purpose: generate AWG microcode for data-enable timing mode. Important symbols are opcode encodings, `awg_generate_instr()`, `awg_generate_line_signal()`, and `sti_awg_generate_code_data_enable_mode()`, which expand timing parameters into a caller-provided instruction RAM buffer; dependencies are just DRM logging and `sti_awg_utils.h`, and the integration role is firmware-style instruction synthesis for another STI display block. Risks/study notes: instruction RAM is capped at 64 entries, only DE-mode generation is present here, and large timings rely on correct instruction splitting to stay within that cap.

## `sources/bpf-next/drivers/gpu/drm/sti/sti_awg_utils.h`
Purpose: public interface for the AWG helper. It declares `AWG_MAX_INST`, the generation parameter/timing structs, and `sti_awg_generate_code_data_enable_mode()`; integration role is a narrow helper ABI for callers that own the output RAM and timing description. Study note: the explicit split between active, blanking, and trailing pixels/lines maps directly to how replay/skip instructions are emitted.
