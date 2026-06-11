## `sources/bpf-next/drivers/interconnect/bulk.c`
- Purpose: thin bulk helper layer for interconnect consumers. It batches `of_icc_get()`, `icc_put()`, bandwidth voting, and enable/disable over `struct icc_bulk_data[]`, including a devres-managed variant.
- Important symbols/configuration: `of_icc_bulk_get()` acquires named DT paths and rolls back on first failure with `icc_bulk_put(i, paths)`; `icc_bulk_set_bw()` and `icc_bulk_enable()` stop on first error; `devm_of_icc_bulk_get()` stores only the caller-owned `paths` pointer and count in `struct icc_bulk_devres`.
- Dependencies/integration: depends directly on core APIs from `interconnect-provider.h`/`core.c` (`of_icc_get`, `icc_put`, `icc_set_bw`, `icc_enable`, `icc_disable`) plus the device resource framework.
- Risks/study notes: bulk set/enable are not transactional across the whole array except `icc_bulk_enable()`’s rollback path; `icc_bulk_set_bw()` leaves earlier successful votes intact on later failure. Devres assumes the caller’s `paths` storage remains valid for device lifetime.

## `sources/bpf-next/drivers/interconnect/core.c`
- Purpose: framework core for provider registration, node/path lifecycle, DT lookup, request aggregation, constraint application, sync-state handling, and debugfs summaries/graph output.
- Important symbols/configuration: global registries `icc_idr`, `icc_providers`, locks `icc_lock`/`icc_bw_lock`; BFS-like `path_find()` builds `reverse` links then `path_init()` creates per-node `icc_req`s; `aggregate_requests()` delegates policy to provider callbacks with boot-time `init_avg/init_peak` floor until `synced_state`; `icc_set_bw()` updates all reqs, aggregates per node, applies provider `set()`, then rolls back on failure.
- Dependencies/integration: integrates DT parsing (`of_parse_phandle_with_args`, provider `xlate`/`xlate_extended`), debugfs, devres, tracepoints, and provider callbacks (`aggregate`, `set`, `get_bw`, `pre_aggregate`, `inter_set`). Everything else in this directory hangs off these exported symbols.
- Risks/study notes: lock ordering is important (`icc_lock` vs `icc_bw_lock`); provider callbacks run under framework locks in some paths. `path_find()` reuses mutable per-node traversal fields (`reverse`, `is_traversed`), so understanding concurrency assumptions matters. `of_icc_get_by_index()` returns `NULL` when `interconnects` is absent but `ERR_PTR()` on real failure, so consumers must distinguish the two.

## `sources/bpf-next/drivers/interconnect/debugfs-client.c`
- Purpose: optional write-enabled debugfs test client for manually creating paths and issuing votes; compiled out by default via `#undef INTERCONNECT_ALLOW_WRITE_DEBUGFS`.
- Important symbols/configuration: global mutable state for `src_node`, `dst_node`, `avg_bw`, `peak_bw`, `tag`, `cur_path`; `icc_get_set()` looks up or reuses cached paths in `debugfs_paths`; `icc_commit_set()` applies tag and bandwidth to `cur_path`.
- Dependencies/integration: depends on the core `icc_get()`, `icc_set_tag()`, `icc_set_bw()`, `icc_put()` APIs and a synthetic `platform_device` used as the requesting device.
- Risks/study notes: intentionally unsafe interface; source comments explicitly avoid exposing a normal Kconfig switch. Memory/path cache lifetime is process-global and never visibly torn down here; RCU only protects string pointer reads, while most lifetime management relies on `debugfs_lock`.

## `sources/bpf-next/drivers/interconnect/icc-clk.c`
- Purpose: adapter that exposes ordinary clocks as an interconnect provider so ICC votes become clock rate changes.
- Important symbols/configuration: `struct icc_clk_provider` embeds `struct icc_provider` plus per-clock `struct icc_clk_node`; `icc_clk_set()` enables/disables the clock based on `src->peak_bw` and programs rate with `icc_units_to_bps`; `icc_clk_get_bw()` reports current clock rate back as peak bandwidth.
- Dependencies/integration: built on common ICC core primitives (`icc_node_create`, `icc_node_add`, `icc_link_create`, `icc_provider_register`) and common clock framework APIs. Uses `of_icc_xlate_onecell()` and publishes a `struct icc_onecell_data` DT view with master/slave node pairs.
- Risks/study notes: only the master node carries clock-backed data; slave nodes are placeholders for path topology. Error unwinding uses `icc_nodes_remove()` but provider memory is devm-managed, so ownership split is worth tracking.

## `sources/bpf-next/drivers/interconnect/icc-kunit.c`
- Purpose: KUnit coverage for core ICC behavior: topology setup, per-path bandwidth voting, aggregation, and bulk operations.
- Important symbols/configuration: constructs a minimal provider with `icc_test_set`, `icc_test_aggregate`, `icc_test_get_bw`; `icc_test_create_path()` manually links `req_node` entries into node `req_list` because it bypasses `icc_get()`; test cases validate link topology, `icc_enable`/`icc_disable`, tag propagation, aggregation on shared bus nodes, and bulk helpers.
- Dependencies/integration: exercises exported core/bulk APIs against a synthetic platform device/provider. It includes `internal.h` to allocate `struct icc_path` directly.
- Risks/study notes: manual mock paths skip provider user-count bookkeeping and path discovery, so these tests validate aggregation semantics more than full lifecycle fidelity. `icc_test_destroy_path()` removes hlist entries directly instead of calling `icc_put()`, so it intentionally bypasses normal teardown paths.

## `sources/bpf-next/drivers/interconnect/imx/Kconfig`
- Purpose: Kconfig entry points for i.MX interconnect support and SoC-specific variants.
- Important symbols/configuration: umbrella `INTERCONNECT_IMX` depends on `ARCH_MXC || COMPILE_TEST`; per-SoC symbols `INTERCONNECT_IMX8MM`, `IMX8MN`, `IMX8MQ`, `IMX8MP` each depend on the umbrella symbol.
- Dependencies/integration: gates compilation of the i.MX common driver and per-SoC topology files in the sibling `Makefile`.
- Risks/study notes: no `select` statements for auxiliary subsystems, so required dependencies must come from code or platform configs elsewhere.

## `sources/bpf-next/drivers/interconnect/imx/Makefile`
- Purpose: build wiring for i.MX interconnect objects.
- Important symbols/configuration: separate module/object names for common `imx-interconnect` and SoC-specific `imx8mm/mq/mn/mp-interconnect`.
- Dependencies/integration: `CONFIG_INTERCONNECT_IMX` builds only `imx.o`; SoC configs build their own driver objects, which call into the exported common registration helpers in `imx.o`.
- Risks/study notes: common code is not automatically selected by SoC configs at Kconfig level here; correctness relies on config dependency structure.

## `sources/bpf-next/drivers/interconnect/imx/imx.c`
- Purpose: shared i.MX ICC provider implementation, including node creation, optional NoC register programming, and PM QoS frequency requests tied to aggregated bandwidth.
- Important symbols/configuration: private `struct imx_icc_node` carries descriptor, optional NoC setting, `qos_dev`, and PM QoS request; `imx_icc_node_set()` programs NoC priority/mode registers for supported fixed-mode settings and converts `avg_bw + peak_bw` into `DEV_PM_QOS_MIN_FREQUENCY`; `imx_icc_register()` allocates onecell data, maps NoC registers if settings are present, registers nodes/links, and then registers the provider.
- Dependencies/integration: depends on generic ICC core plus `dev_pm_qos_*`, OF phandle lookup, `of_find_device_by_node`, and optional MMIO via `devm_of_iomap`. Per-SoC files contribute node descriptors and optional `imx_icc_noc_setting[]`.
- Risks/study notes: `imx_icc_node_add()` detects duplicate node creation by checking `node->data` after `icc_node_create()`, implying precreated placeholder nodes can exist. `imx_icc_node_init_qos()` logs `%pOF` after `of_node_put(dn)`, so reasoning about pointer lifetime is worth checking. Only fixed and unconfigured NoC modes are handled here.

## `sources/bpf-next/drivers/interconnect/imx/imx.h`
- Purpose: shared ABI/header for i.MX ICC descriptors, constants, and registration helpers.
- Important symbols/configuration: defines NoC register offsets, mode constants, `struct imx_icc_provider`, adjustment descriptor `imx_icc_node_adj_desc`, topology descriptor `imx_icc_node_desc`, and register setting descriptor `imx_icc_noc_setting`. Helper macros `DEFINE_BUS_INTERCONNECT`, `DEFINE_BUS_MASTER`, `DEFINE_BUS_SLAVE` generate static node tables.
- Dependencies/integration: used by common `imx.c` and per-SoC topology files; embeds generic `struct icc_provider`.
- Risks/study notes: `icc_onecell_data` indexing in common code uses raw node IDs, so per-SoC IDs must stay dense enough for allocation size and consistent with DT bindings.

## `sources/bpf-next/drivers/interconnect/imx/imx8mm.c`
- Purpose: static topology definition and platform driver for i.MX8MM interconnect.
- Important symbols/configuration: defines DRAM and main NOC adjustment factors (`bw_div = 16`), then a flattened `nodes[]` graph using the macros from `imx.h`; probe is a one-liner to `imx_icc_register(..., NULL)`.
- Dependencies/integration: depends on DT binding IDs from `<dt-bindings/interconnect/imx8mm.h>` and the shared i.MX registration path. No NoC settings table means only PM QoS-style scaling is used.
- Risks/study notes: topology is intentionally simplified versus the full hardware bus graph; skipped/merged NICs mean path granularity is coarse by design.

## `sources/bpf-next/drivers/interconnect/imx/imx8mn.c`
- Purpose: static topology and driver for i.MX8MN.
- Important symbols/configuration: same pattern as i.MX8MM but with `bw_div = 4` adjustments and a topology tailored to MN blocks such as GPU, CSI1/2, ISI, USB, audio, and ENET.
- Dependencies/integration: uses `<dt-bindings/interconnect/imx8mn.h>` plus shared `imx_icc_register`.
- Risks/study notes: again a simplified topology; any mismatch between DT binding IDs and the `nodes[]` array directly affects onecell translation.

## `sources/bpf-next/drivers/interconnect/imx/imx8mp.c`
- Purpose: i.MX8MP topology plus per-node NoC priority register configuration.
- Important symbols/configuration: large `noc_setting_nodes[]` table keyed by binding IDs programs fixed priorities and optional `ext_control`; several interconnect nodes are explicitly marked `IMX_NOC_MODE_UNCONFIGURED`; probe passes both `nodes[]` and `noc_setting_nodes` into `imx_icc_register()`.
- Dependencies/integration: relies on shared `imx.c` support for MMIO NoC programming and PM QoS, plus `<dt-bindings/interconnect/fsl,imx8mp.h>`.
- Risks/study notes: settings table is sparse-by-index and keyed by numeric node IDs, so binding changes are dangerous. Unsupported modes in common code fail with `-EOPNOTSUPP`.

## `sources/bpf-next/drivers/interconnect/imx/imx8mq.c`
- Purpose: static topology and driver for i.MX8MQ.
- Important symbols/configuration: uses `bw_div = 4` adjustments, defines mixed display/video/USB/audio/ENET graph, and sets driver `.sync_state = icc_sync_state`.
- Dependencies/integration: uses `<dt-bindings/interconnect/imx8mq.h>` and shared `imx_icc_register`.
- Risks/study notes: unlike some sibling drivers, this one explicitly opts into the framework’s sync-state callback, which affects how boot-time initial bandwidth floors are cleared.

## `sources/bpf-next/drivers/interconnect/internal.h`
- Purpose: private core header for internal request/path structures and a couple of non-UAPI helpers.
- Important symbols/configuration: `struct icc_req` stores node linkage, owning device, enable flag, optional tag, and avg/peak votes; `struct icc_path` is a flex-array of `icc_req`s with a name and hop count.
- Dependencies/integration: included by `core.c`, tests, and the debugfs client; also exposes internal-only declarations for `icc_get()` and `icc_debugfs_client_init()`.
- Risks/study notes: request enable state is part of aggregation semantics, so disabled paths remain attached to node request lists but contribute zero bandwidth.

## `sources/bpf-next/drivers/interconnect/mediatek/Kconfig`
- Purpose: Kconfig menu for MediaTek EMI interconnect drivers.
- Important symbols/configuration: umbrella bool `INTERCONNECT_MTK`; shared `INTERCONNECT_MTK_DVFSRC_EMI` depends on `MTK_DVFSRC`; platform tristates for `MT8183`, `MT8195`, `MT8196` depend on the shared EMI symbol.
- Dependencies/integration: reflects that these drivers talk to the MediaTek DVFSRC MCU rather than standalone NoC hardware programming.
- Risks/study notes: base symbol is `bool`, so SoC drivers cannot be modules unless the umbrella is built in; that may be deliberate but is worth noticing.

## `sources/bpf-next/drivers/interconnect/mediatek/Makefile`
- Purpose: build rules for MediaTek ICC sources.
- Important symbols/configuration: common `icc-emi.o` is built by `CONFIG_INTERCONNECT_MTK_DVFSRC_EMI`; SoC objects are attached to SoC config symbols.
- Dependencies/integration: SoC drivers are thin data-only frontends over `icc-emi.o`.
- Risks/study notes: `mt8196.o` is guarded by `CONFIG_INTERCONNECT_MTK_MT8195` instead of `CONFIG_INTERCONNECT_MTK_MT8196`, which looks like a likely build wiring bug in the visible snippet.

## `sources/bpf-next/drivers/interconnect/mediatek/icc-emi.c`
- Purpose: common MediaTek EMI provider that aggregates bandwidth and sends DVFSRC commands for average, peak, or HRT bandwidth.
- Important symbols/configuration: `mtk_emi_icc_aggregate()` saturates `agg_avg` on overflow and mirrors results into `struct mtk_icc_node`’s `sum_avg/max_peak`; `mtk_emi_icc_set()` interprets destination endpoint `ep` values `0/1/2` as pass-through, normal EMI, or HRT EMI, issuing different `mtk_dvfsrc_send_request()` commands; probe creates nodes from a descriptor table and registers a onecell provider.
- Dependencies/integration: depends on the ICC core and MediaTek DVFSRC API. Node topology and endpoint semantics come from SoC-local static tables in sibling files.
- Risks/study notes: aggregation stores into `u64` per-node fields but the generic `agg_avg/agg_peak` API is still `u32`; saturation behavior only affects the generic aggregate output, not the per-node `u64`. `icc_link_create()` return values are ignored inside the inner loop.

## `sources/bpf-next/drivers/interconnect/mediatek/icc-emi.h`
- Purpose: shared descriptor header for MediaTek EMI ICC nodes and SoC descriptors.
- Important symbols/configuration: `struct mtk_icc_node` carries display name, endpoint type, ID, accumulated `sum_avg/max_peak`, and flex-array links; `struct mtk_icc_desc` packages a sparse node table and node count.
- Dependencies/integration: consumed by `icc-emi.c` and SoC topology files. Endpoint `ep` meanings are implemented in `mtk_emi_icc_set()`.
- Risks/study notes: `name` is `unsigned char *`, not `const char *`; visible callers use string literals, so mutability is not intended.

## `sources/bpf-next/drivers/interconnect/mediatek/mt8183.c`
- Purpose: static MT8183 EMI topology and driver binding.
- Important symbols/configuration: defines a small DDR-centric graph with masters for CPU/GPU/MMSYS plus multimedia subports that funnel into `MASTER_MMSYS`, then into `SLAVE_DDR_EMI`; `mt8183_emi_icc` wraps the sparse node array for match data.
- Dependencies/integration: driver is just `mtk_emi_icc_probe/remove` with OF match `"mediatek,mt8183-emi"` and `.sync_state = icc_sync_state`.
- Risks/study notes: all topology semantics are encoded statically in link arrays; there is no runtime validation beyond node creation/linking.

## `sources/bpf-next/drivers/interconnect/mediatek/mt8195.c`
- Purpose: MT8195 EMI topology with both normal DDR and HRT DDR endpoint trees.
- Important symbols/configuration: adds more system masters (VPU, MDLA, UFS, PCIe, USB, WiFi, BT, netsys, dbgif) and a second `SLAVE_HRT_DDR_EMI` subtree for display/media HRT paths.
- Dependencies/integration: same common `mtk_emi_icc_probe/remove` path; OF compatible is `"mediatek,mt8195-emi"`.
- Risks/study notes: endpoint type `2` is only meaningful because common code maps it to `MTK_DVFSRC_CMD_HRT_BW`; topology correctness depends on the split between normal and HRT masters.

## `sources/bpf-next/drivers/interconnect/mediatek/mt8196.c`
- Purpose: MT8196 EMI topology, extending the MT8195 pattern with more MCU ports and an HRT ADSP path.
- Important symbols/configuration: adds `MASTER_MCU_{0..4}` and `MASTER_HRT_ADSP`; otherwise follows the same sparse-table descriptor model with normal DDR and HRT DDR roots.
- Dependencies/integration: hooks into the same common EMI provider with OF compatible `"mediatek,mt8196-emi"`.
- Risks/study notes: because the visible `mediatek/Makefile` appears to mis-key `mt8196.o`, this file’s build reachability is questionable in the shown subset.

## `sources/bpf-next/drivers/interconnect/qcom/Kconfig`
- Purpose: very large Kconfig surface for Qualcomm interconnect families: legacy SMD RPM, RPMh/BCM-voter based QNoC, and OSM L3.
- Important symbols/configuration: `INTERCONNECT_QCOM` is the umbrella; `INTERCONNECT_QCOM_RPMH_POSSIBLE` encodes “RPMh or COMPILE_TEST” logic and is reused by many modern SoCs; most modern SoC entries `select INTERCONNECT_QCOM_RPMH` and `INTERCONNECT_QCOM_BCM_VOTER`, while older ones select `INTERCONNECT_QCOM_SMD_RPM`.
- Dependencies/integration: drives build selection for the `Makefile` objects and implicitly partitions the codebase into SMD RPM vs RPMh backends.
- Risks/study notes: there are many SoC-specific symbols; studying dependency chains is important because some drivers are modules only when deep RPMh prerequisites permit it.

## `sources/bpf-next/drivers/interconnect/qcom/Makefile`
- Purpose: build map for Qualcomm ICC common code, BCM voter support, SMD RPM helpers, RPMh helpers, and a large set of SoC topology objects.
- Important symbols/configuration: umbrella library `interconnect_qcom.o` only includes `icc-common.o`; other SoC objects are separate modules/objects selected per config. `icc-smd-rpm.o` is a composite of `smd-rpm.o icc-rpm.o icc-rpm-clocks.o`.
- Dependencies/integration: mirrors the Kconfig split between SMD RPM, RPMh, BCM voter, and individual SoC topology descriptions.
- Risks/study notes: object naming is inconsistent but conventional for kernel Makefiles; verifying which common backend a given SoC uses requires cross-reading Kconfig and this file.

## `sources/bpf-next/drivers/interconnect/qcom/bcm-voter.c`
- Purpose: RPMh-side Bus Clock Manager vote aggregation and commit engine for Qualcomm modern NoCs.
- Important symbols/configuration: `struct bcm_voter` tracks a device node, commit/ws lists, and `tcs_wait`; `bcm_aggregate()` and `bcm_aggregate_mask()` convert per-node aggregates into BCM `vote_x/vote_y` bucket votes; `tcs_list_gen()` batches commands by VCD and payload limits; `qcom_icc_bcm_voter_commit()` emits ACTIVE, then conditional WAKE/SLEEP RPMh batches and maintains the persistent wake/sleep delta list.
- Dependencies/integration: depends on `qcom_icc_bcm`/bucket metadata from unseen `icc-rpmh.h`, RPMh/TCS APIs, and DT phandles via `of_bcm_voter_get()`. RPMh SoC topology files attach BCM sets to node descriptors consumed elsewhere.
- Risks/study notes: commit semantics are subtle because only the last BCM in a VCD group carries the commit bit; batching logic exists specifically to avoid splitting a VCD group. `ws_list` persists across commits, so stale state handling is worth studying when debugging wake/sleep mismatches.

## `sources/bpf-next/drivers/interconnect/qcom/bcm-voter.h`
- Purpose: public local header for BCM voter lookup/add/commit helpers.
- Important symbols/configuration: exports `of_bcm_voter_get()`, `qcom_icc_bcm_voter_add()`, and `qcom_icc_bcm_voter_commit()`.
- Dependencies/integration: includes command DB, RPMh, TCS, and local `icc-rpmh.h`, so it is specifically for RPMh-backed Qualcomm providers.
- Risks/study notes: no structure definitions are exposed here beyond forward usage; users depend on `icc-rpmh.h` for BCM/node types.

## `sources/bpf-next/drivers/interconnect/qcom/eliza.c`
- Purpose: static RPMh NoC topology description for the Qualcomm Eliza platform family.
- Important symbols/configuration: hundreds of static `qcom_icc_node` instances describe fabric ports, bus widths/channels, QoS boxes, and graph edges; static `qcom_icc_bcm` instances group nodes into BCM resources; `qcom_icc_desc` blocks package per-fabric node arrays plus BCM arrays for `qcom_icc_rpmh_probe`.
- Dependencies/integration: consumes `bcm-voter.h` and unseen RPMh backend definitions from `icc-rpmh.h`; binds many DT compatibles to the same generic RPMh probe/remove pair and uses `.sync_state = icc_sync_state`.
- Risks/study notes: this file is data-heavy rather than algorithm-heavy; correctness hinges on consistency between binding IDs, node arrays, BCM membership, and QoS register offsets. Study it as a topology database feeding shared backend code, not as self-contained logic.

## `sources/bpf-next/drivers/interconnect/qcom/glymur.c`
- Purpose: static RPMh NoC topology description for Qualcomm Glymur, with some runtime adjustments for compatible variants such as Mahua.
- Important symbols/configuration: same pattern as `eliza.c` but also provides per-fabric `regmap_config`s and a custom `glymur_qnoc_probe()` that mutates selected node/channel/buswidth/table entries based on `device_is_compatible()`. Descriptors attach QoS clock requirements, BCM sets, and node tables for many subfabrics.
- Dependencies/integration: plugs into the unseen `qcom_icc_rpmh_probe/remove` backend; relies on `bcm-voter.h`, `icc-rpmh.h`, DT binding IDs, and regmap-backed QoS programming.
- Risks/study notes: the probe mutates global static structures in place, which is simple but means variant behavior is not isolated per instance. Like `eliza.c`, the main study task is mapping static topology/QoS/BCM data to the common RPMh backend.

## `sources/bpf-next/drivers/interconnect/qcom/icc-common.c`
- Purpose: small Qualcomm helper translating extended OF ICC specifiers into `{ node, tag }`.
- Important symbols/configuration: `qcom_icc_xlate_extended()` calls generic `of_icc_xlate_onecell()`, allocates `struct icc_node_data`, copies the node pointer, and interprets a second DT argument as `tag`; extra arguments only trigger a warning.
- Dependencies/integration: used by Qualcomm providers that need per-path bucket tags, and fits into the core’s `provider->xlate_extended` hook.
- Risks/study notes: only up to two arguments are meaningful here; any richer DT encoding would need a different translator.

## `sources/bpf-next/drivers/interconnect/qcom/icc-common.h`
- Purpose: local declaration header for Qualcomm’s extended xlate helper.
- Important symbols/configuration: declares `qcom_icc_xlate_extended()`.
- Dependencies/integration: included by SMD RPM and likely RPMh common backend code to expose tag-aware DT translation.
- Risks/study notes: minimal header; semantics live entirely in the `.c` file and the core’s `struct icc_node_data` contract.

## `sources/bpf-next/drivers/interconnect/qcom/icc-rpm-clocks.c`
- Purpose: exports constant `rpm_clk_resource` descriptors for common Qualcomm RPM-controlled bus/branch clocks.
- Important symbols/configuration: defines resources like `aggre1_clk`, `bimc_clk`, `bus_0_clk`, `qup_clk`, plus branch-clock variants with `branch = true`.
- Dependencies/integration: consumed by Qualcomm SMD RPM topology files/backends through `icc-rpm.h` declarations.
- Risks/study notes: pure data/ABI glue; resource type and ID values must match RPM firmware expectations.

## `sources/bpf-next/drivers/interconnect/qcom/icc-rpm.c`
- Purpose: common Qualcomm SMD RPM backend implementing QoS register programming, bandwidth aggregation by RPM state buckets, RPM bus votes, bus-clock scaling, and generic provider probe/remove.
- Important symbols/configuration: QoS helpers handle QNOC/BIMC/NoC register formats; `qcom_icc_pre_bw_aggregate()` zeros per-state sums, `qcom_icc_bw_aggregate()` distributes votes by `tag` buckets (defaulting to `RPM_ALWAYS_TAG`), `qcom_icc_calc_rate()` converts aggregate bandwidth to per-node/per-provider clock rates, and `qcom_icc_set()` sends RPM master/slave requests plus provider/node clock votes. `qnoc_probe()` allocates `qcom_icc_provider`, optional regmap, clocks, creates nodes/links, applies AP-owned QoS once, registers the provider, and optionally populates child devices.
- Dependencies/integration: depends on generic ICC core, SMD RPM transport helpers declared in `icc-rpm.h`, regmap, clocks, OF match data, and Qualcomm-specific node descriptors from per-SoC files.
- Risks/study notes: many behaviors are backend-type dependent (`QCOM_ICC_BIMC/QNOC/NOC`); studying `qcom_icc_set()` is key because it mixes aggregation, firmware votes, provider bus clock votes, and node-specific clock votes. Probe-time QoS programming happens before provider registration and with interface clocks temporarily enabled, which is an important hardware requirement.

## `sources/bpf-next/drivers/interconnect/qcom/icc-rpm.h`
- Purpose: shared header for the Qualcomm SMD RPM backend’s data model and helpers.
- Important symbols/configuration: defines `struct rpm_clk_resource`, `struct qcom_icc_provider`, `struct qcom_icc_qos`, `struct qcom_icc_node`, and `struct qcom_icc_desc`; exposes enum `qcom_icc_type`, QoS mode constants, common clock-resource externs, and backend probe/RPM transport declarations.
- Dependencies/integration: consumed by `icc-rpm.c`, `icc-rpm-clocks.c`, and SoC topology files; bridges generic ICC concepts to Qualcomm-specific firmware and QoS metadata.
- Risks/study notes: `qcom_icc_node` carries both topology (`links`) and live aggregate state (`sum_avg/max_peak`, `bus_clk_rate`), so static node tables are mutated at runtime. Distinguish this SMD RPM model from the unseen RPMh model used by `eliza.c`/`glymur.c`; they share concepts but not necessarily structures.
