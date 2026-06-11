## `sources/bpf-next/tools/testing/selftests/damon/sysfs_update_schemes_tried_regions_wss_estimation.py`
Purpose: selftest for DAMON sysfs “tried bytes” as a working-set-size estimator. `pass_wss_estimation()` launches `./access_memory`, builds a `_damon_sysfs.Kdamonds` tree targeting that PID, repeatedly calls `update_schemes_tried_bytes()`, then checks 50th/75th percentile error against a 20% threshold; the main loop doubles region size from 10 MiB to 160 MiB to work around TLB coverage hiding accesses. Risk/study note: strongly timing- and platform-dependent, and it hard-exits on any control failure.

## `sources/bpf-next/tools/testing/selftests/devices/error_logs/Makefile`
Minimal kselftest registration: `TEST_PROGS := test_device_error_logs.py`, then `include ../../lib.mk`. Integration role is only to have the Python log-scan test discovered and run by the selftests harness.

## `sources/bpf-next/tools/testing/selftests/devices/error_logs/test_device_error_logs.py`
Purpose: parse `/dev/kmsg`, extract structured records with `RE_log` / `RE_tag`, group logs by `DEVICE`, and fail one ksft test per device that emitted severity `<= PREFIX_ERROR` (`3`). Important symbols are global `logs`, `error_log_per_device`, `parse_kmsg()`, and `generate_per_device_error_log()`; on success it intentionally reports plan `0` and prints “No device error logs found”. Risk/study note: the final in-progress `current_log` is never appended at EOF unless another log header arrives, so the last kernel message can be missed.

## `sources/bpf-next/tools/testing/selftests/devices/probe/Makefile`
Registers `test_discoverable_devices.py` and ships board metadata via `TEST_FILES := boards`. Integration is straightforward selftest packaging through `../../lib.mk`.

## `sources/bpf-next/tools/testing/selftests/devices/probe/boards/Dell Inc.,XPS 13 9300.yaml`
Board manifest describing expected discoverable devices on this DMI-identified Dell platform. It defines one `pci-controller` root and nested PCI/USB children by topology `path`, plus USB interface expectations for camera and Bluetooth; study note: the root controller is intentionally left without `acpi-uid`, so matching assumes there is only one PCI host controller.

## `sources/bpf-next/tools/testing/selftests/devices/probe/boards/google,spherion.yaml`
Reference board manifest for a DT-based Chromebook and also an in-file schema guide. It shows controller identification via `dt-mmio` / `of-fullname-regex` / `usb-version`, child `path` encoding rules for USB and PCI, and leaf expectations such as bound USB interfaces; integration role is as canonical input for `test_discoverable_devices.py`.

## `sources/bpf-next/tools/testing/selftests/devices/probe/test_discoverable_devices.py`
Purpose: discover USB/PCI controllers in sysfs, select a matching board YAML from DT compatible or DMI IDs, then recursively verify each expected device exists and has a bound driver. Important symbols: controller discovery (`find_pci_controller_dirs`, `find_usb_controller_dirs`), sysfs metadata readers (`get_dt_mmio`, `get_of_fullname`, `get_acpi_uid`, `get_usb_version`, `get_usb_busnum`), recursive matcher (`parse_device_tree_node`), and synthetic `meta.pathname` generation for stable test names. Risk/study note: `get_dt_mmio()` / `get_of_fullname()` use broad `except:` and keep walking parents forever if metadata never appears; the script is also tightly coupled to sysfs naming and `ip -d`/ACPI/DT conventions.

## `sources/bpf-next/tools/testing/selftests/dm-verity/Makefile`
Registers shell test `test-dm-verity-keyring.sh` through `../lib.mk`. No extra build logic beyond selftest discovery.

## `sources/bpf-next/tools/testing/selftests/dm-verity/test-dm-verity-keyring.sh`
Purpose: end-to-end dm-verity keyring exercise covering unsealed/signature-required mode and sealed/default mode. Important flows are module lifecycle (`load_dm_verity_module`, `unload_dm_verity_module`), certificate generation/upload/sealing (`generate_keys`, `generate_named_key`, `upload_named_key`, `seal_keyring`), verity image/signature creation (`create_verity_hash`, `create_detached_signature`, `sign_root_hash_with_key`), and scenario tests for multiple keys, corrupted signatures, sealed-key rejection, and empty sealed keyring behavior. Dependencies are heavy: root, `openssl`, `veritysetup`, `keyctl`, `losetup`, `dmsetup`, `modprobe`, `dmesg`; risk note: it mutates kernel module state, clears dmesg, and relies on runtime probing rather than ksft assertions.

## `sources/bpf-next/tools/testing/selftests/dmabuf-heaps/Makefile`
Builds a static C test binary `dmabuf-heap` with kernel headers via `$(KHDR_INCLUDES)`. Integration role is selftest binary generation, not runtime logic.

## `sources/bpf-next/tools/testing/selftests/dmabuf-heaps/dmabuf-heap.c`
Purpose: validate dma-heap allocation, mmap/write/sync behavior, importer interop via vgem/DRM PRIME, zeroing guarantees, ioctl forward/backward-compatibility, and expected error handling for every heap in `/dev/dma_heap`. Important helpers are `dmabuf_heap_alloc*()`, `dmabuf_sync()`, vgem helpers (`open_vgem`, `import_vgem_fd`, `close_handle`), and test entrypoints `test_alloc_and_import`, `test_alloc_zeroed`, `test_alloc_compat`, `test_alloc_errors`; plan size is `11 * numer_of_heaps()`. Risk/study note: success path in `test_alloc_and_import()` returns before closing/unmapping several resources, and `numer_of_heaps()` never closes the directory stream.

## `sources/bpf-next/tools/testing/selftests/drivers/dma-buf/Makefile`
Registers generated binary `udmabuf` and pulls in kernel headers. `top_srcdir` is exported for the broader selftests build environment.

## `sources/bpf-next/tools/testing/selftests/drivers/dma-buf/udmabuf.c`
Purpose: exercise `/dev/udmabuf` creation ABI, error validation, and page migration semantics for normal and hugepage-backed memfds. Important symbols are `create_memfd_with_seals()`, `create_udmabuf_list()`, `compare_chunks()`, and the seven main checks for alignment/size rejection, non-memfd rejection, basic creation, 4K migration, hugepage migration, and pin-before-write behavior. Risk/study note: `compare_chunks()` owns and unmaps both mappings internally, which is easy to misuse, and the hugepage cases assume `MFD_HUGETLB` support on the host.

## `sources/bpf-next/tools/testing/selftests/drivers/gpu/drm_mm.sh`
Tiny module-based smoke test for `test-drm_mm`: skip if the module is unavailable, otherwise load then unload it and print success. Integration role is to trigger in-kernel DRM MM API selftests with kselftest-style exit codes.

## `sources/bpf-next/tools/testing/selftests/drivers/gpu/i915.sh`
Hardware-independent i915 selftest launcher: unload `i915`, reload it with `mock_selftests=-1`, then unload again. Risk/study note: it directly manipulates the live GPU driver module and only reports coarse `[SKIP]` / `[FAIL]` / `ok`.

## `sources/bpf-next/tools/testing/selftests/drivers/net/Makefile`
Top-level net driver selftests manifest: includes shared Python/shell helper trees, lists generated helpers like `napi_id_helper`, enumerates Python tests, and wires YNL code generation for `psp` via `../../net/ynl.mk`. Integration role is mostly build/discovery orchestration for the driver-focused networking suite.

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/Makefile`
Manifest for bonding selftests: enumerates shell tests, ships shared topology/helper scripts, and pulls in common forwarding/net libraries. No logic beyond organizing the bonding regression suite.

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond-arp-interval-causes-panic.sh`
Purpose: regression reproducer for a historical bonding panic when switching from mode 1 to mode 0 with `arp_interval`/`arp_ip_target`. It builds client/server namespaces with a veth pair, proves connectivity in each configuration, and sets `/proc/sys/kernel/panic` to force reboot if the kernel oopses; risk note: it changes a global panic timeout and does not restore it.

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond-break-lacpdu-tx.sh`
Regression test for LACPDU transmission after changing a bond MAC address. It builds bridge+bond+veth topology, re-applies a bond sysfs parameter, then counts `0x8809` traffic with tc flower and `slowwait_for_counter`; dependencies are `../../../net/forwarding/lib.sh` and tc tooling.

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond-eth-type-change.sh`
Purpose: verify bond device Ethernet type/flags remain correct when enslaved bonds temporarily change type through non-Ethernet membership. Important helpers are `bond_test_enslave_type_change()` and `bond_check_flags()`, which expect both `MASTER` and `SLAVE` flags after bouncing through `nlmon` and nested bonds. Risk/study note: the type-change trigger suppresses stderr on the enslave/nomaster operations, so diagnosis is intentionally minimal.

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond-lladdr-target.sh`
Regression for using an IPv6 link-local target in `ns_ip6_target`/ARP validation mode. It builds switch/host namespaces, waits for the bridge link-local address to pass DAD, configures a mode-1 bond with `arp_validate 3 arp_interval 1000`, and checks the bond reaches `LOWER_UP`; timing sensitivity around DAD and namespace setup is the main risk.

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_ipsec_offload.sh`
Purpose: validate XFRM/IPsec offload over an active-backup bond using `netdevsim` debugfs state. Key flows are namespace/netdevsim setup (`setup_env`, `setup_bond`), SA/policy creation on `bond0`, active-slave discovery with `jq`, failover retest, and final verification that SAs are removed from both netdevsim ports. Dependencies include debugfs, `netdevsim`, `jq`, `ip xfrm`, and shared `net/lib.sh`; risk note: it is hardware-simulation-specific and inspects brittle debugfs strings like `SA count=2 tx=3`.

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_lacp_prio.sh`
Purpose: check per-port `actor_port_prio` support and aggregator reselection in 802.3ad across one client bond and two switch-side bonds. Important helpers are `setup_links()`, `test_port_prio_setting()`, and `test_agg_reselect()`, which read `ip -d -j` JSON with `cmd_jq` and intentionally flap links to force reselection. Risk/study note: correctness depends on short sleeps and on kernel JSON fields such as `ad_aggregator_id`.

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_macvlan_ipvlan.sh`
Purpose: verify macvlan bridge mode and ipvlan L2 mode over a bond across multiple bond modes. It reuses `bond_topo_2d1c.sh`, creates two extra namespaces, repeatedly `bond_reset`s the server bond, then exercises a full IPv4/IPv6 connectivity matrix between client, server, and xvlan endpoints; risk note: large matrix plus fixed sleeps makes it deflake-prone.

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_options.sh`
Large option-coverage suite for mode 1/5/6 behavior: `prio`, `arp_validate`, `num_grat_arp`, `fail_over_mac`, and VLAN-over-bond checks. Important helpers include skip probes (`skip_prio`, `skip_ns`), state trackers (`active_slave_changed`, `check_active_slave`), traffic/counter tests (`garp_test`, `vlan_over_bond_*`), and MAC-policy checks (`check_all_mac_same`, `check_backup_slave_mac_inherit`, etc.). Risk/study note: there is a likely typo in `arp_validate_mcast()` using `${m_maddr}` instead of `${g_maddr}`, and the suite depends heavily on `jq`, tc counters, and timing.

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_passive_lacp.sh`
Purpose: validate `lacp_active off` semantics in 802.3ad. It creates two two-port bonds across namespaces, counts LACPDU packets with tc, checks `ad_actor_oper_port_state_str` flags, and ensures the passive side does not transmit or mark ports active while the active side continues operating; study note: waits are intentionally long because LACP pacing/state transitions are slow.

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_stacked_header_parse.sh`
Regression test for infinite recursion in `bond_header_parse()` with stacked bonds and a non-Ethernet GRE slave. It sets up dummy -> GRE -> bond0 -> bond1, runs `tcpdump` on the top bond to trigger AF_PACKET cooked parsing, injects a GRE packet with Scapy, and treats a non-hanging capture as success; dependency risk is explicit (`tcpdump`, `python3`, `scapy`, `timeout`).

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_topo_2d1c.sh`
Shared topology library for one server bond with two slaves, one bridge gateway, and one client. Important exports are namespace/IP/MAC globals, lifecycle helpers (`gateway_create`, `server_create`, `client_create`, `setup_prepare`, `cleanup`), `bond_reset()`, and `bond_check_connection()`; integration role is foundation for many bonding tests. Risk/study note: slave count is inferred by grepping `^eth`, so extra interfaces in the namespace change behavior.

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_topo_3d1c.sh`
Thin extension of `bond_topo_2d1c.sh` that adds a third slave/MAC and overrides `setup_prepare()` to add `eth2`/`s2`. Risk note: it sources `bond_topo_2d1c.sh` by bare relative name, so execution context must keep the script directory as cwd or source path.

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/dev_addr_lists.sh`
Purpose: validate bonding cleanup of unicast/multicast address lists and LACPDU multicast listener programming. It reuses `lag_lib.sh` for generic LAG cleanup tests in mode 1 and 802.3ad, and has `bond_listen_lacpdu_multicast()` to verify the `01:80:c2:00:00:02` entry appears/disappears on slaves as the bond goes up/down. Risk/study note: the test manually calls `cleanup` inside helper flow and also relies on a trap.

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/lag_lib.sh`
Shared LAG helper library for both bonding and team-style tests. Important pieces are `test_LAG_cleanup()` for uc/mc address propagation cleanup, namespace/topology constructors (`lag_setup2x2`, `lag_setup_network`, `lag_cleanup`), and bond recovery primitives (`create_bond`, `test_bond_recovery`). Risk/study note: state is global (`NAMESPACES`, `SWITCH`, `CLIENT`), so helpers are not reentrant.

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/mode-1-recovery-updelay.sh`
Wrapper regression for bond mode 1 recovery with various `updelay` values. It just sets up the generic lag topology and repeatedly calls `test_bond_recovery mode 1 miimon 100 updelay ...`; integration role is parameter sweep, not standalone logic.

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/mode-2-recovery-updelay.sh`
Same structure as the mode-1 script, but for bond mode 2. Study note: it depends entirely on `lag_lib.sh` semantics and uses the same connectivity/recovery oracle.

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/netcons_over_bonding.sh`
Purpose: stress coexistence rules between bonding and netconsole/netpoll using four `netdevsim` ports across TX/RX namespaces. Important flows are bond creation/linking, dynamic netconsole target setup, positive test of netpoll on the bond device, negative tests on enslaved/IFF_DISABLE_NETPOLL devices, and transitions where bond membership changes while netconsole is enabled. Risk/study note: this mutates live modules, configfs, `/proc/sys/kernel/printk`, and `/tmp`, and uses shared shell helpers from `lib_netcons.sh` for most cleanup.

## `sources/bpf-next/tools/testing/selftests/drivers/net/dsa/Makefile`
Manifest for DSA wrappers around generic forwarding tests. It ships `forwarding.config`, re-exports the shared forwarding scripts as `TEST_INCLUDES`, and only lists the wrapper scripts plus `test_bridge_fdb_stress.sh`; `tc_taprio.sh` exists in-tree but is not in `TEST_PROGS`.

## `sources/bpf-next/tools/testing/selftests/drivers/net/dsa/bridge_locked_port.sh`
Thin wrapper: source local `forwarding.config`, `cd` into `../../../net/forwarding/`, then source the shared script with the same basename. Integration role is parameterizing a generic forwarding test for DSA; risk is that basename/config coupling must stay exact.

## `sources/bpf-next/tools/testing/selftests/drivers/net/dsa/bridge_mdb.sh`
Same wrapper pattern as above for the MDB forwarding test. Dependencies and risks are the same: forwarding config must match the expectations of the shared script.

## `sources/bpf-next/tools/testing/selftests/drivers/net/dsa/bridge_mld.sh`
Same DSA wrapper pattern for the multicast listener discovery forwarding test. There is no local logic beyond config injection and cwd redirection.

## `sources/bpf-next/tools/testing/selftests/drivers/net/dsa/bridge_vlan_aware.sh`
Wrapper for the shared VLAN-aware bridge test under DSA-specific forwarding config. Study note: because it `source`s rather than executes, shared script variables/functions run in the wrapper shell context.

## `sources/bpf-next/tools/testing/selftests/drivers/net/dsa/bridge_vlan_mcast.sh`
Wrapper for the shared bridge VLAN multicast test. Integration role is only to bind the generic test to DSA topology/config.

## `sources/bpf-next/tools/testing/selftests/drivers/net/dsa/bridge_vlan_unaware.sh`
Wrapper for the shared VLAN-unaware bridge test. Risk note: failures in `cd` or missing shared scripts terminate early with `exit 1`.

## `sources/bpf-next/tools/testing/selftests/drivers/net/dsa/local_termination.sh`
Wrapper for the generic local-termination forwarding test with DSA config. No unique logic beyond forwarding.config injection.

## `sources/bpf-next/tools/testing/selftests/drivers/net/dsa/no_forwarding.sh`
Wrapper for the generic “no forwarding” test. Same structure, same dependency on the matching shared script name.

## `sources/bpf-next/tools/testing/selftests/drivers/net/dsa/run_net_forwarding_test.sh`
Wrapper for the shared `run_net_forwarding_test.sh`. Integration role is to run generic net forwarding orchestration under DSA’s local config.

## `sources/bpf-next/tools/testing/selftests/drivers/net/dsa/tc_actions.sh`
Wrapper for the shared TC actions forwarding test. Again, all behavior lives in the sourced net/forwarding script.

## `sources/bpf-next/tools/testing/selftests/drivers/net/dsa/tc_taprio.sh`
Wrapper for the shared `tc_taprio.sh` test in `net/forwarding`. Not listed in the DSA Makefile’s `TEST_PROGS`, so it appears to be present for manual use or future inclusion.

## `sources/bpf-next/tools/testing/selftests/drivers/net/dsa/test_bridge_fdb_stress.sh`
Purpose: concurrency stress for DSA bridge FDB offload by hammering `bridge fdb add/del` in a background loop while repeatedly dumping the FDB in foreground. It uses one provided test interface, a temporary `br0`, and leaves pass/fail largely to absence of kernel errors; study note: it does not assert user-space return values beyond basic setup and explicitly asks the reader to inspect kernel logs.

## `sources/bpf-next/tools/testing/selftests/drivers/net/gro.py`
Purpose: broad GRO conformance suite plus GRO capacity probing across SW GRO, HW GRO, and LRO modes and multiple protocols (`ipv4`, `ipv6`, `ipip`, `ip6ip6`). Important symbols are helper setup functions for MAC resolution, ethtool feature flips, queue isolation/count control, `_run_gro_bin()` for the external `gro` helper, the variant generators `_gro_variants()` / `_capacity_variants()`, and `test_gro_capacity()` which correlates helper output with qstats. Dependencies are heavy (`NetDrvEpEnv`, remote execution, `ethtool`, `ip`, qstats, optional XDP workaround); risk note: retries intentionally mask GRO flakiness and some slow-machine failures are ignored by policy.

## `sources/bpf-next/tools/testing/selftests/drivers/net/hds.py`
Purpose: validate ethtool netlink `rings_get`/`rings_set` handling for TCP header/data split (HDS), threshold programming, XDP interactions, and legacy ioctl non-interference. Important functions are `_get_hds_mode`, `_defer_reset_hds`/`_hds_reset`, `set_hds_enable/disable`, threshold setters, XDP tests, and ioctl perturbation helpers; the test passes an `EthtoolFamily()` object as `netnl` because ring operations are ethtool netlink calls. Risk/study note: `set_xdp` and `enabled_set_xdp` are each defined twice, with later definitions shadowing earlier ones, which is easy to miss during maintenance.

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/Makefile`
Hardware-net selftests build manifest. It compile-probes `liburing`/`io_uring_register_ifq` support to conditionally include `iou-zcrx`, lists many Python/shell tests, generates YNL helpers (`ncdevmem`, `toeplitz`), builds BPF objects, and includes both `ynl.mk` and `bpf.mk`; risk note: the feature probe is build-host-dependent and silently excludes tests when dependencies are old.

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/csum.py`
Purpose: wrap the existing `csum` binary to test NIC RX/TX checksum offload over IPv4/IPv6 using a remote peer. Important helpers are `test_receive`, `test_transmit`, `test_builder`, and `check_nic_features()` which probes ethtool active bits for tx/rx checksum capabilities before generating cases. Integration role is orchestration rather than packet crafting; risk note: it depends on `cfg.bin_local/bin_remote` deployment and skips large parts of the matrix when offloads are disabled.

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/devlink_port_split.py`
Purpose: test devlink port split/unsplit behavior based on reported lane counts and splittability. Important symbols are `devlink_ports` (JSON discovery of physical ports), `get_max_lanes`, `get_split_ability`, `split`/`unsplit`, `exists_and_lanes`, and `validate_devlink_output`; integration is via direct `devlink -j` subprocess calls. Risk/study note: it assumes split child netdev names follow `<name>s<idx>` and treats any stderr as suspicious, both of which are tool/driver-fragile.

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/devlink_rate_tc_bw.py`
Purpose: verify VF devlink-rate traffic-class bandwidth distribution, especially 20/80 share between TC3/TC4 with and without explicit TC mapping. Important components are `BandwidthValidator`, switchdev/SR-IOV/VF/representor setup (`setup_vf`, `get_vf_info`, `setup_bridge`, `setup_devlink_rate`), VLAN mapping on the VF, parallel iperf measurement via `measure_bandwidth`/`run_bandwidth_test`, and mlx5-specific pass/xfail handling. Dependencies are extensive: SR-IOV, representors, devlink rate netlink, bridge, VLAN, remote iperf; risk note: the test hardcodes a 1 Gbps tx cap and 12% tolerance.

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/devmem.py`
Purpose: exercise the generated `ncdevmem` helper for RX, TX, chunked TX, and HDS receive across a range of payload sizes. Important symbols are cached capability probe `require_devmem()`, disruptive tests `check_rx`/`check_tx`/`check_tx_chunks`, and `check_rx_hds()` which loops from 1 byte to 8192 bytes. Risk/study note: it relies on `socat`, random ports, remote execution, and a disruptive decorator because it directly drives data paths.

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/ethtool.sh`
Purpose: link training/autonegotiation matrix test between two interfaces. Important helpers are the speed/advertisement encoders (`hex_speed_value_get`, `subset_of_common_speeds_get`, `speed_to_advertise_get`) and scenario tests for forced equal speeds, forced unequal speeds, mixed autoneg modes, subset advertisement, highest-speed selection, and incompatible advertised speeds. Risk/study note: most logic parses human-readable `ethtool` output and header-derived mode constants, so format drift is a maintenance hazard.

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/ethtool_extended_state.sh`
Purpose: validate ethtool extended “Link detected” states/substates for missing partner, force-mode mismatch, and no-cable. Important helper `ethtool_ext_state()` extracts the parenthesized state text from `ethtool` output and the tests poll it with `busywait`; risk note: this is pure text parsing and depends on exact ethtool phrasing.

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/ethtool_lib.sh`
Shared helper library for the ethtool shell suites. It derives link-mode bit mappings from `/usr/include/linux/ethtool.h` with awk (`speeds_arr_get`), parses supported/advertised modes from `ethtool` output (`dev_speeds_get`), computes common/different speeds, and wraps `ethtool -s` in `ethtool_set`; risk note: both kernel headers and ethtool textual layout are treated as a stable API even though they are not.

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/ethtool_mm.sh`
Purpose: test MAC Merge / frame preemption controls through `ethtool --set-mm`, mqprio FP configuration, traffic accounting, verification success/failure, and LLDP-based additional-fragment-size advertisement. Important flows are `manual_with_verification`, `manual_without_verification`, `manual_failed_verification`, `lldp_change_add_frag_size`, and `traffic_test`, which checks standard MAC counters. Dependencies include LLDP (`lldptool`, `lldpad`), tc mqprio FP support, MM ethtool support, and optional PMAC stats; risk note: sleeps drive state convergence instead of events.

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/ethtool_rmon.sh`
Purpose: validate RMON RX/TX histogram buckets by sending traffic sized to hit each advertised bucket and checking JSON counter deltas. Important helpers are `ensure_mtu`, `bucket_test`, and `rmon_histogram`, with KTAP plan size derived from actual bucket count. Risk/study note: large bucket sizes may require raising MTUs on both peers, and unsupported buckets are skipped/xfail rather than normalized.

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/ethtool_std_stats.sh`
Purpose: verify standard `eth-ctrl`, `eth-mac`, and `pause` counter groups. Core helper `traffic_test()` snapshots counters, sends crafted traffic with Mausezahn, re-reads counters, and applies exact or lower-bound checks; tests cover error counters, collision counters, broadcast/multicast tx/rx octet/packet counts, and pause frames. Risk/study note: many counters are treated as exact-zero or monotonic lower bounds, so behavior on partially conformant drivers is surfaced as xfail/skip via KTAP.

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/gro_hw.py`
Purpose: HW-GRO-focused tests that verify queue statistics and packet ordering rather than protocol-level coalescing rules. Important pieces are queue isolation (`_setup_isolated_queue`), HW GRO enablement with the generic-XDP workaround (`_setup_hw_gro`), external `gro` helper execution (`_run_gro_test`), qstats validation (`_check_gro_stats`), and variants for different flow counts in `test_gro_order`. Risk/study note: ordering checks are intentionally strict and can fail on benign network reordering fabrics.

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/hw_stats_l3.sh`
Purpose: validate `ip stats set dev ... l3_stats on` offloaded counters on a VLAN-routed interface. Important lifecycle is topology/VRF/router setup, packet generators for rx/tx IPv4/IPv6, `_test_stats` counter-delta polling through `hw_stats_get`, plus re-enable/reapply/report-on-destroy paths (`respin_enablement`, `reapply_config`, `test_stats_report_*`, `test_double_enable`). Risk/study note: it assumes real hardware offload (`hw_stats_info.used=true`) and repeatedly tears down/rebuilds L3 config to probe driver state retention.

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/hw_stats_l3_gre.sh`
Purpose: extend L3 stats validation to GRE tunnel netdevices (`g1a`, `g2a`) using the shared flat IP-tunnel topology from `ipip_lib.sh`. It enables `l3_stats` on both GRE devices, sends 21 IPv4 packets to compensate for first-packet trapping, and verifies tx/rx packet counters rise by at least 20; risk note: only no-key GRE is covered and only IPv4 traffic is exercised.

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/iou-zcrx.c`
Purpose: C selftest binary for io_uring zero-copy receive interface queues. Important symbols are the local ABI mirror `struct t_io_uring_zcrx_ifq_reg`, zero-copy setup in `setup_zcrx()`, multishot/oneshot receive submission (`add_recvzc*`), CQE processing (`process_accept`, `process_recvzc`), server/client modes, hugepage-backed area allocation when large receive buffers are requested, and strict payload verification over a TCP stream. Dependencies are low-level and ABI-sensitive (`liburing`, `io_uring_register_ifq`, packet queue IDs, huge pages, interface index resolution); risk/study note: the copied registration struct can drift from the kernel/liburing definition, and the program uses custom skip code `42` rather than normal kselftest shell skip conventions.
