## `sources/bpf-next/drivers/gpu/drm/bridge/ti-sn65dsi86.c`
- Purpose: full DRM bridge driver for TI SN65DSI86 (MIPI DSI to eDP/DP), plus auxiliary subdevices for DP AUX, bridge, GPIO, and PWM to break probe-order cycles.
- Important symbols/config: `struct ti_sn65dsi86` owns regmap/aux/bridge/DSI/runtime PM state; extensive register definitions drive link setup; `ti_sn_aux_transfer()` implements AUX transactions with runtime PM + `comms_mutex`; `ti_sn_bridge_atomic_enable()` computes DSI rate, DP lane count/rate, ASSR/scrambler policy, performs link training, then programs timings/stream enable; optional GPIO/PWM blocks are gated by `CONFIG_OF_GPIO` / `CONFIG_PWM`.
- Dependencies/integration/risk/study notes: depends on regmap, DRM bridge/connector/AUX helpers, runtime PM, DT graph, regulators/clocks/GPIO/I2C; integrates as top-level I2C driver then spawns auxiliary devices and registers a `drm_bridge_connector`; key risks are timing/power sequencing races, HPD semantics differing between eDP and DP, partial failure paths around runtime PM/IRQ/pin mux ownership, and register writes often ignore return values.

## `sources/bpf-next/drivers/gpu/drm/bridge/ti-tdp158.c`
- Purpose: minimal DRM bridge wrapper for TI TDP158 that powers regulators and asserts an enable GPIO around bridge enable/disable.
- Important symbols/config: `struct tdp158` stores next bridge, `enable`, `vcc`, `vdd`; `tdp158_enable()`/`tdp158_disable()` only manage supplies and GPIO; `tdp158_attach()` chains to downstream bridge.
- Dependencies/integration/risk/study notes: I2C probe uses `devm_drm_bridge_alloc`, `devm_drm_of_get_bridge`, regulators, and optional GPIO; integration role is a transparent bridge in a DRM chain; risks are very limited feature coverage (no mode validation, no status/EDID/HPD handling), regulator disable errors ignored, and no sequencing delays/checks.

## `sources/bpf-next/drivers/gpu/drm/bridge/ti-tfp410.c`
- Purpose: DRM bridge/connector driver for TI TFP410 DVI transmitter, supporting both platform and I2C instantiation, downstream EDID/HPD delegation, bus-format/timing configuration, and optional powerdown GPIO.
- Important symbols/config: `struct tfp410` embeds both `drm_bridge` and `drm_connector`; `tfp410_attach()` creates a connector unless `NO_CONNECTOR`, enables downstream HPD callback with debounce work, and propagates DDC; `tfp410_parse_timings()` derives bus flags/format from DT (`pclk-sample`, `bus-width`, `ti,deskew`) or defaults in I2C mode; `tfp410_mode_valid()` enforces 25-165 MHz.
- Dependencies/integration/risk/study notes: relies on DRM connector helpers, downstream bridge ops, DT graph, GPIO, delayed work; integration role is a bridge that can terminate the chain with its own connector instead of using bridge_connector helper; risks are that I2C mode does not actually program chip timings, fallback no-EDID modes are generic only, and dual registration paths require matching teardown discipline.

## `sources/bpf-next/drivers/gpu/drm/bridge/ti-tpd12s015.c`
- Purpose: bridge for TI TPD12S015 HDMI level shifter/ESD protector, mainly exposing HPD and controlling level shifter / charge pump GPIOs.
- Important symbols/config: `tpd12s015_attach()` requires `DRM_BRIDGE_ATTACH_NO_CONNECTOR`, attaches downstream bridge, enables `ls_oe_gpio`, and waits for DC-DC startup; `tpd12s015_detect()` reads `hpd_gpio`; optional threaded IRQ calls `drm_bridge_hpd_notify()`.
- Dependencies/integration/risk/study notes: platform driver using DT graph and indexed GPIOs; integration role is an HDMIA bridge that contributes detect/HPD behavior ahead of the next bridge; risks are strict GPIO index ordering in DT, no error recovery once LS output is enabled, and very thin functionality beyond HPD/power gating.

## `sources/bpf-next/drivers/gpu/drm/bridge/waveshare-dsi.c`
- Purpose: I2C-controlled Waveshare DSI-to-DPI bridge driver that also exposes a backlight and attaches to a remote MIPI DSI host plus downstream panel bridge.
- Important symbols/config: `struct ws_bridge` tracks regmap, backlight, next bridge; `ws_bridge_attach_dsi()` registers a synthetic DSI device, sets RGB888/video/non-continuous clock flags, and reads lane count from DT with fallback to 2 lanes; enable/disable toggles register `0xad` plus backlight, and backlight writes brightness through `0xab`/`0xaa`.
- Dependencies/integration/risk/study notes: depends on regmap, I2C, MIPI DSI host APIs, panel bridge conversion, backlight framework, DT graph; integration role is a simple DRM bridge of type `DRM_MODE_CONNECTOR_DPI`; risks are probe-time register writes without validation/documentation, no detach/remove path beyond devm, and backlight/register write failures are ignored.

## `sources/bpf-next/drivers/gpu/drm/ci/build-igt.sh`
- Purpose: CI script to build and install `igt-gpu-tools`, generate a flattened `ci-testlist.txt`, package `/igt`, and upload it to S3-backed artifacts.
- Important symbols/config: `generate_testlist()` parses `test-list.txt`, expands subtests by running each binary with `--list-subtests`, and writes `ci-testlist.txt`; Meson options explicitly disable overlay/chamelium/valgrind and may disable `xe_driver` on ARM/ARM64; `IGT_VERSION`, `KERNEL_ARCH`, `FDO_CI_CONCURRENT`, and S3 vars steer behavior.
- Dependencies/integration/risk/study notes: depends on git, meson, ninja, architecture-specific library paths, and `ci-fairy s3cp`; integration role is upstream of test jobs that download `igt.tar.gz`; risks are shell parsing fragility, silent `|| true` on subtest enumeration masking broken tests, and hardcoded library paths.

## `sources/bpf-next/drivers/gpu/drm/ci/build.sh`
- Purpose: main kernel CI build script for DRM-focused cross-arch builds, optional external-fixes merges, config mutation, packaging, and artifact upload.
- Important symbols/config: chooses `GCC_ARCH`, `DEBIAN_ARCH`, and curated `DEVICE_TREES` by `KERNEL_ARCH`; rewrites linker PATH to force `bfd`; merges external-fixes branches if present; builds kernel image, DTBs, modules, copies CI payloads into `install/`, optionally uploads individual files and `kernel-files.tar.zst`.
- Dependencies/integration/risk/study notes: depends on Debian packages, `.gitlab-ci/container/*` hooks, `merge_config.sh`, `scripts/config`, S3 upload tooling; integration role is artifact producer for device/LAVA/software-driver test jobs; risks are mutable git state in CI, branch-based pull logic altering build input, and many commands assume environment variables are correctly populated.

## `sources/bpf-next/drivers/gpu/drm/ci/build.yml`
- Purpose: GitLab CI job definitions for architecture-specific kernel builds and IGT builds.
- Important symbols/config: `.build` template runs `drivers/gpu/drm/ci/build.sh`; `.build:arm32`, `.build:arm64`, `.build:x86_64` set `DEFCONFIG`, `KERNEL_IMAGE_NAME`, `KERNEL_ARCH`; `igt:*` jobs override script to `build-igt.sh`; `testing:*` add debug Kconfig options, upload enablement, and merge fragments.
- Dependencies/integration/risk/study notes: extends shared templates and tags from imported CI configs; integration role is the build layer feeding later static-check, kunit, and hardware/software test stages; risks are duplicated arch-specific values across jobs and reliance on imported templates/rules not visible here.

## `sources/bpf-next/drivers/gpu/drm/ci/check-devicetrees.yml`
- Purpose: GitLab CI definitions for DT schema validation jobs (`dtbs_check` and `dt_binding_check`).
- Important symbols/config: `.dt-check-base` installs LLVM + Python venv + `dtschema`, sets `SCHEMA="display:gpu"`, and treats exit code `102` as allowed failure for warnings-only cases; per-job `SCRIPT_NAME` chooses `dtbs-check.sh` or `dt-binding-check.sh`.
- Dependencies/integration/risk/study notes: depends on `.build:*` templates and shell scripts in this directory; integration role is static validation focused on DRM/display DT bindings and compiled DTBs; risk is that warnings are surfaced only as special exit code and schema scope is constrained to `display:gpu`.

## `sources/bpf-next/drivers/gpu/drm/ci/check-patch.py`
- Purpose: MR-only helper to run `scripts/checkpatch.pl` across all commits since merge-base with the target branch.
- Important symbols/config: constructs `repourl` from `CI_MERGE_REQUEST_PROJECT_PATH`, fetches target branch into a temporary remote, computes `ancestor` via `git merge-base`, then runs `checkpatch.pl --git ancestor...` using `CHECKPATCH_TYPES`.
- Dependencies/integration/risk/study notes: depends on GitLab MR env vars and local `scripts/checkpatch.pl`; integration role is style/policy validation in static checks; risks are direct environment-variable assumptions, no structured parsing of `checkpatch` output, and the unused `errors` variable indicates dead code.

## `sources/bpf-next/drivers/gpu/drm/ci/container.yml`
- Purpose: CI variables file defining extra Debian packages for build/test container flavors and disabling unused container jobs.
- Important symbols/config: sets `CI_REPOSITORY_URL`/`CI_COMMIT_SHA` override for drm-ci reuse; per-image `EXTRA_LOCAL_PACKAGES` extend package sets for build/test images; many inherited jobs are disabled with `when: never`.
- Dependencies/integration/risk/study notes: integrates with imported freedesktop CI templates; role is container composition rather than runtime logic; risk is drift between package lists and actual job needs, especially duplicated cross-arch dependency sets.

## `sources/bpf-next/drivers/gpu/drm/ci/dt-binding-check.sh`
- Purpose: shell wrapper for `make dt_binding_check` under a pre-created Python venv.
- Important symbols/config: activates `VENV_PATH`, runs `make -j... dt_binding_check DT_SCHEMA_FILES=...`, captures stderr in `dt-binding-check.log`, exits `102` if log is non-empty despite build success.
- Dependencies/integration/risk/study notes: depends on venv/bootstrap from CI YAML and kernel build system target support; integration role is bindings-focused validation; risk is that all stderr is treated as warnings/errors log, so tool noise changes job result semantics.

## `sources/bpf-next/drivers/gpu/drm/ci/dtbs-check.sh`
- Purpose: shell wrapper for `make dtbs_check` with LLVM toolchain wiring.
- Important symbols/config: requires `KERNEL_ARCH` and `LLVM_VERSION`, invokes `setup-llvm-links.sh`, seeds `defconfig`, runs `make ... dtbs_check`, and uses the same exit-102-on-log-nonempty convention.
- Dependencies/integration/risk/study notes: depends on clang/lld packages and kernel DT validation targets; integration role is compiled DTB schema validation by architecture; risks are resetting config to plain `defconfig` instead of job-specific fragments and stderr-as-warning heuristics.

## `sources/bpf-next/drivers/gpu/drm/ci/gitlab-ci.yml`
- Purpose: top-level DRM CI pipeline composition file combining imported Mesa/freedesktop templates with local build/test/static-check/KUnit jobs and global variables/rules.
- Important symbols/config: defines artifact URLs, S3/JWT handling, upstream kernel branch, pinned Mesa/drm-ci revisions, default `before_script` that downloads Mesa CI payload, and reusable rule blocks (`.build-rules`, `.container-rules`, etc.); includes many external/local YAML files and enumerates pipeline stages.
- Dependencies/integration/risk/study notes: heavily depends on external GitLab projects and raw URL includes; integration role is the orchestration root for the whole CI subset; risks are high coupling to external commit SHAs, many indirect rule sources not visible here, and complex scheduling semantics split across local/imported files.

## `sources/bpf-next/drivers/gpu/drm/ci/igt_runner.sh`
- Purpose: DUT-side test runner for IGT that loads kernel modules if needed, downloads packaged IGT artifacts, shards the caselist, runs `igt-runner`, emits JUnit via `deqp-runner`, and flags lockdep regressions.
- Important symbols/config: exports `IGT_FORCE_DRIVER`, augments `PATH`/`LD_LIBRARY_PATH`, moves modules for selected drivers, applies optional skip/flake/baseline files from `/install/xfails`, appends `core_getversion` if missing, and returns `101` on detected lockdep failure.
- Dependencies/integration/risk/study notes: depends on environment from Mesa CI `setup-test-env.sh`, S3-hosted `igt.tar.gz`, `igt-runner`, `deqp-runner`; integration role is the common execution payload for hardware and software-driver test jobs; risks include architecture detection via `uname -m`, odd `tar --zstd` use against `.gz`, and implicit reliance on debugfs paths.

## `sources/bpf-next/drivers/gpu/drm/ci/image-tags.yml`
- Purpose: variable-only file pinning container, kernel, package repo, firmware, and optional component tags used across CI jobs.
- Important symbols/config: `CONTAINER_TAG` fans out to Debian build/test tags; `KERNEL_TAG`, `KERNEL_REPO`, `PKG_REPO_REV`, `FIRMWARE_TAG`, and conditional build tags define immutable inputs.
- Dependencies/integration/risk/study notes: integrates via variable expansion in imported/local GitLab jobs; role is reproducibility/control of external images and artifacts; risk is central tag drift affecting many jobs simultaneously.

## `sources/bpf-next/drivers/gpu/drm/ci/kunit.sh`
- Purpose: shell wrapper to run DRM KUnit tests under `tools/testing/kunit/kunit.py`.
- Important symbols/config: requires `KERNEL_ARCH`/`LLVM_VERSION`, invokes `setup-llvm-links.sh`, prepends `/usr/bin`, and runs with `--kunitconfig=drivers/gpu/drm/tests` plus `LLVM=1`.
- Dependencies/integration/risk/study notes: depends on KUnit tooling and QEMU packages provided by job YAML; integration role is fast architecture-specific unit-test execution; risk is minimal error handling beyond shell `set -euo pipefail`.

## `sources/bpf-next/drivers/gpu/drm/ci/kunit.yml`
- Purpose: GitLab CI KUnit job definitions for arm32, arm64, and x86_64.
- Important symbols/config: `.kunit-packages` installs LLVM stack; `.kunit-base` runs `drivers/gpu/drm/ci/kunit.sh`; per-arch jobs extend build templates and add matching QEMU system packages.
- Dependencies/integration/risk/study notes: depends on build templates for arch variables and on KUnit shell wrapper; role is the KUnit stage layer; risk is duplication across arches and no per-arch config customization beyond QEMU package choice.

## `sources/bpf-next/drivers/gpu/drm/ci/lava-submit.sh`
- Purpose: prepares DUT environment and submits a LAVA job with overlays for firmware and freshly built kernel artifacts.
- Important symbols/config: sources `FDO_CI_BASH_HELPERS`, resolves rootfs via `fdo_find_s3_path`, writes filtered env vars to `dut-env-vars.sh`, builds `LAVA_EXTRA_OVERLAYS`, then invokes `lava-job-submitter` with many CI-provided parameters.
- Dependencies/integration/risk/study notes: depends on helper shell functions, S3 artifact layout, and `lava-job-submitter`; integration role is the bridge from build artifacts to farm execution; risks are strong dependence on env correctness and extensive indirect behavior hidden in external tooling.

## `sources/bpf-next/drivers/gpu/drm/ci/setup-llvm-links.sh`
- Purpose: normalize versioned LLVM tools into unversioned `/usr/bin/*` symlinks for kernel build scripts that expect generic names.
- Important symbols/config: links `clang`, `clang++`, `ld.lld`, `lld`, `llvm-ar`, `llvm-nm`, `llvm-objcopy`, `llvm-readelf`, `llvm-strip` from `${LLVM_VERSION}` binaries.
- Dependencies/integration/risk/study notes: consumed by DT/KUnit scripts; role is environment preparation; risk is mutating `/usr/bin` inside the container and assuming `which <tool-${LLVM_VERSION}>` succeeds.

## `sources/bpf-next/drivers/gpu/drm/ci/static-checks.yml`
- Purpose: GitLab CI definition for the `check-patch` static-check job.
- Important symbols/config: runs only for merge-request pipelines, extends x86_64 build container, and passes a curated `CHECKPATCH_TYPES` list to `check-patch.py`.
- Dependencies/integration/risk/study notes: depends on the Python helper and CI env vars; integration role is commit-policy/style gate; risk is narrow rule coverage and tightly curated type list that may miss other classes.

## `sources/bpf-next/drivers/gpu/drm/ci/test.yml`
- Purpose: defines hardware LAVA IGT jobs and software-driver test jobs for multiple GPU/display stacks.
- Important symbols/config: `.lava-test` extracts `install.tar` then runs `lava-submit.sh`; `.lava-igt:*` specialize arch and dependencies; large matrix of device jobs sets `DRIVER_NAME`, `DEVICE_TYPE`, `DTB`, boot method, firmware overlays, shard counts, and runner tags; `.software-driver` uses `crosvm-runner.sh` with `igt_runner.sh`.
- Dependencies/integration/risk/study notes: depends on imported farm/test templates, previously built kernel + IGT artifacts, and `install` payloads; integration role is execution matrix definition; risk is large duplication and many per-device constants that must stay aligned with artifact naming and farm capabilities.

## `sources/bpf-next/drivers/gpu/drm/clients/Kconfig`
- Purpose: Kconfig surface for in-kernel DRM clients, especially fbdev emulation and the newer boot logger client.
- Important symbols/config: `DRM_CLIENT_LIB` and `DRM_CLIENT_SELECTION` gate library/client setup; `DRM_FBDEV_EMULATION`, `DRM_FBDEV_OVERALLOC`, and `DRM_FBDEV_LEAK_PHYS_SMEM` tune fbdev behavior; `DRM_CLIENT_LOG` enables logger client; choice between `DRM_CLIENT_DEFAULT_FBDEV` and `DRM_CLIENT_DEFAULT_LOG` feeds string `CONFIG_DRM_CLIENT_DEFAULT`.
- Dependencies/integration/risk/study notes: depends on `DRM`; role is compile-time policy for `drm_client_setup.c`; risks center on legacy fbdev compatibility, unsafe `LEAK_PHYS_SMEM`, and default-client behavior changing boot/runtime UX.

## `sources/bpf-next/drivers/gpu/drm/clients/Makefile`
- Purpose: builds the DRM client support library object set.
- Important symbols/config: `drm_client_lib-y := drm_client_setup.o` plus conditional `drm_log.o` and `drm_fbdev_client.o`; `subdir-ccflags-y += -I$(src)/..` exposes sibling DRM headers.
- Dependencies/integration/risk/study notes: tightly coupled to Kconfig symbols in the same directory; role is link-time composition; risk is low, mostly ensuring optional objects match config guards.

## `sources/bpf-next/drivers/gpu/drm/clients/drm_client_internal.h`
- Purpose: small internal header exposing optional client setup hooks with stubbed-out inline fallbacks.
- Important symbols/config: `drm_fbdev_client_setup()` and `drm_log_register()` are declared conditionally on `CONFIG_DRM_FBDEV_EMULATION` / `CONFIG_DRM_CLIENT_LOG`.
- Dependencies/integration/risk/study notes: consumed by `drm_client_setup.c`; role is compile-time decoupling between common setup and optional client implementations; risk is minimal.

## `sources/bpf-next/drivers/gpu/drm/clients/drm_client_setup.c`
- Purpose: common entry point that chooses and initializes the in-kernel DRM client after device registration.
- Important symbols/config: module parameter `active` overrides `CONFIG_DRM_CLIENT_DEFAULT`; `drm_client_setup()` checks `DRIVER_MODESET`, selects fbdev or log client by string comparison, and warns on unknown values; convenience wrappers convert FOURCC or legacy color mode into the same path.
- Dependencies/integration/risk/study notes: depends on driver feature flags, `drm_format_info()`, and optional implementations behind config guards; integration role is the public API drivers call after `drm_dev_register()`; risk is string-based selection with runtime/module-param override and legacy color-mode wrapper kept for compatibility.

## `sources/bpf-next/drivers/gpu/drm/clients/drm_fbdev_client.c`
- Purpose: implements the fbdev-emulation DRM client on top of `drm_fb_helper`.
- Important symbols/config: `drm_fbdev_client_funcs` wires free/unregister/restore/hotplug/suspend/resume into DRM client infrastructure; `drm_fbdev_client_setup()` chooses `color_mode` from explicit format or `preferred_depth`, allocates/prepares `drm_fb_helper`, initializes/registers the client, and relies on later hotplug to finish initial config.
- Dependencies/integration/risk/study notes: depends on fb helper and client subsystems; integration role is selected by `drm_client_setup()` when fbdev is active; risks are split initialization across setup/hotplug paths, warnings rather than hard failures if device already registered/fb_helper exists, and depth/bpp mapping still uses legacy color-mode concepts.

## `sources/bpf-next/drivers/gpu/drm/clients/drm_log.c`
- Purpose: implements a simple DRM-backed boot logger client that registers a console and renders kernel messages into dumb framebuffers.
- Important symbols/config: module param `scale` controls integer glyph scaling; `struct drm_log` owns a DRM client, console, lock, and per-scanout buffers; `drm_log_init_client()` probes modesets, creates per-CRTC scanouts with formats convertible from XRGB8888, commits them, and later `drm_log_write_thread()` draws wrapped log lines with timestamp-prefix coloring.
- Dependencies/integration/risk/study notes: depends on console/nbcon infrastructure, DRM client buffer APIs, font helpers, drawing helpers, and internal DRM master acquisition; integration role is selected by `drm_client_setup()` when `active=log`; risks are memory/per-scanout cost, limited format support, wrapping/line-clearing behavior rather than scrolling, and dependence on internal DRM master ownership at write time.

## `sources/bpf-next/drivers/gpu/drm/display/Kconfig`
- Purpose: Kconfig menu for DRM display helper subsystems such as bridge connector, DP AUX chardev/bus, DP tunnel/CEC helpers, DSC, HDCP, and HDMI helper families.
- Important symbols/config: `DRM_DISPLAY_HELPER` is the umbrella tristate; sub-options select other helper blocks (`DRM_BRIDGE_CONNECTOR`, `DRM_DISPLAY_DP_AUX_CHARDEV`, `DRM_DISPLAY_DP_AUX_CEC`, `DRM_DISPLAY_DP_TUNNEL`, HDMI/HDCP/DSC helpers).
- Dependencies/integration/risk/study notes: compile-time surface for the `drivers/gpu/drm/display` objects; role is feature gating for helper modules used by bridge and connector code; risk is mostly configuration combinatorics.

## `sources/bpf-next/drivers/gpu/drm/display/Makefile`
- Purpose: object composition for DRM display helper code.
- Important symbols/config: builds standalone `drm_dp_aux_bus.o` under `CONFIG_DRM_DISPLAY_DP_AUX_BUS`; aggregates `drm_display_helper.o` from conditional helper objects like `drm_bridge_connector.o`, DP helper/MST/tunnel code, HDMI helper families, DP AUX chardev, and DP CEC.
- Dependencies/integration/risk/study notes: mirrors Kconfig closely; role is build-time stitching of helper module contents; low direct risk.

## `sources/bpf-next/drivers/gpu/drm/display/drm_bridge_connector.c`
- Purpose: generic DRM connector implementation that wraps a whole bridge chain and delegates EDID/detect/HPD/audio/CEC/HDMI infoframe responsibilities to the appropriate bridge(s).
- Important symbols/config: `struct drm_bridge_connector` caches the last relevant bridge for EDID/HPD/detect/modes/HDMI/audio/CEC; connector funcs implement detect/hotplug/debugfs/reset; helper funcs implement mode discovery and HDMI atomic checks; `drm_bridge_connector_init()` scans the bridge chain, validates op/func consistency, initializes either plain or HDMI-aware connector state, attaches optional HDMI audio/CEC infrastructure, sets polling mode, orientation, and HDCP property.
- Dependencies/integration/risk/study notes: depends on bridge op flags being accurate and on downstream bridge funcs meeting strict contracts; integration role is the common terminator for bridge chains used by drivers like `ti-sn65dsi86`; main risks are complex validation/selection logic, `-EBUSY` if multiple bridges advertise overlapping capabilities, and subtle behavior changes based on bridge ordering in the chain.

## `sources/bpf-next/drivers/gpu/drm/display/drm_display_helper_mod.c`
- Purpose: tiny module init/exit wrapper for display helper support that currently initializes and tears down the DP AUX devnode support.
- Important symbols/config: `drm_display_helper_module_init()` calls `drm_dp_aux_dev_init()`; exit calls `drm_dp_aux_dev_exit()`.
- Dependencies/integration/risk/study notes: depends on internal DP AUX chardev helper; role is module lifecycle glue; risk is low but future helper init ordering would need to stay centralized here.

## `sources/bpf-next/drivers/gpu/drm/display/drm_dp_aux_bus.c`
- Purpose: implements the DP AUX bus, allowing endpoint devices (typically eDP panels) to probe as children of a `drm_dp_aux` provider and access the AUX bus directly.
- Important symbols/config: custom `bus_type dp_aux_bus_type`; `of_dp_aux_populate_bus()` finds `aux-bus` DT children, allocates `dp_aux_ep_device_with_data`, marks the node populated, and registers a child device; `dp_aux_ep_probe()` attaches PM domain power, invokes endpoint probe, and optionally runs a `done_probing` callback; devm wrappers and depopulate helpers manage teardown.
- Dependencies/integration/risk/study notes: depends on OF, runtime PM/power domains, `drm_dp_aux`; integration role is infrastructure used by drivers like `ti-sn65dsi86` via `devm_of_dp_aux_populate_ep_devices`; risks are single-child assumptions, OF_POPULATED bookkeeping, and special handling forbidding `done_probing()` from deferring.

## `sources/bpf-next/drivers/gpu/drm/display/drm_dp_aux_dev.c`
- Purpose: exposes each registered DP AUX channel as a character device `/dev/drm_dp_auxN` for userspace DPCD reads/writes.
- Important symbols/config: `struct drm_dp_aux_dev` tracks minor, `drm_dp_aux *`, refcount, and `usecount`; `auxdev_read_iter()`/`auxdev_write_iter()` chunk operations to `DP_AUX_MAX_PAYLOAD_BYTES` and cap seek range at 1 MiB; registration allocates an IDR slot and creates a class device; unregister removes IDR entry, waits for active use to drain, and destroys the device.
- Dependencies/integration/risk/study notes: depends on chrdev/class infrastructure and DPCD helpers; integration role is optional helper under `CONFIG_DRM_DISPLAY_DP_AUX_CHARDEV`; risks are concurrency around unregister/usecount, raw userspace access to arbitrary DPCD offsets, and no policy beyond device-node permissions.

## `sources/bpf-next/drivers/gpu/drm/display/drm_dp_cec.c`
- Purpose: helper support for CEC tunneling over DisplayPort AUX, including adapter creation, IRQ handling, EDID/HPD-driven lifecycle, and CEC adapter ops.
- Important symbols/config: module param `drm_dp_cec_unregister_delay` debounces unregister after HPD loss; adapter ops implement enable/logical-address/transmit/monitor-all/status using DPCD registers; `drm_dp_cec_irq()` handles DP CEC IRQs; `drm_dp_cec_attach()`/`unset_edid()` create/update/invalidate/unregister the CEC adapter based on capability and EDID presence.
- Dependencies/integration/risk/study notes: depends on media CEC core, DP DPCD helpers, connector metadata, delayed work; integration role is optional DP-to-HDMI/branch-device helper used by connectors with AUX; risks are hardware variability called out in comments, especially many adapters advertising tunneling but not wiring the CEC pin, plus no MST support.

## `sources/bpf-next/drivers/gpu/drm/display/drm_dp_dual_mode_helper.c`
- Purpose: helper library for DP dual-mode (DP++) adapters and LSPCON devices over the DDC/I2C path.
- Important symbols/config: `drm_dp_dual_mode_read()`/`write()` abstract adapter register I/O; detection logic reads HDMI ID and adaptor ID to classify type1/type2/LSPCON; helpers expose max TMDS clock and TMDS output enable state; LSPCON mode helpers read/write mode registers with retry/timeout loops.
- Dependencies/integration/risk/study notes: depends on I2C and DRM logging; integration role is utility code for DP++ source drivers deciding limits and controlling adapter behavior; risks include ambiguous detection for some type1/native-HDMI cases, retries/workarounds needed for flaky hardware, and write-read verification loops for low-power LSPCON behavior.
