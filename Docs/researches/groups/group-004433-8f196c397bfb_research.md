## `sources/bpf-next/tools/net/ynl/pyynl/ynl_gen_c.py`
- Purpose: primary YNL code generator; reads a YAML netlink family spec and emits `user`, `kernel`, or `uapi` C headers/sources.
- Core model: `Family`, `Operation`, `AttrSet`, `EnumSet`, `Struct`, `Selector`, and a large `Type` hierarchy (`TypeScalar`, `TypeString`, `TypeNest`, `TypeSubMessage`, `TypeIndexedArray`, `TypeMultiAttr`, etc.) that map schema attribute kinds to generated C layout, parsing, put/free/setter helpers, and kernel `nla_policy` / user typol tables.
- Important flow: `Family.resolve()` builds root attribute sets, nested structs, selector passing, hooks, and kernel policy mode; `RenderInfo` captures per-op/per-mode emission context; `CodeWriter` handles indentation, wrapped prototypes, temp-file compare/write, and `#ifdef` blocks; `main()` parses CLI flags and dispatches to `render_uapi()` or user/kernel emission paths.
- Dependencies: local `lib` module types (`SpecFamily`, `SpecAttr`, etc.), `pyyaml`, filesystem tools (`tempfile`, `filecmp`, `shutil`), and kernel/YNL naming conventions. Generated code assumes `ynl.h`, netlink helpers, UAPI headers, and generated family headers exist.
- Integration role: this is the ABI-facing bridge from YAML specs to all generated C client/server stubs, policies, enum stringifiers, request/reply structs, nested free/parse/put routines, and family metadata.
- Risks/study notes: heavy state mutation during `resolve()`, many unsupported cases deliberately raise `Exception`; memory ownership is encoded by generation rules (`malloc/free`, `count/len/present` metadata), so schema mistakes can surface as generated leaks/double-frees or parse failures. Kernel policy generation changes behavior based on `kernel-policy` (`global`/`per-op`/`split`) and family type (`genetlink` vs classic raw netlink).

## `sources/bpf-next/tools/net/ynl/pyynl/ynl_gen_rst.py`
- Purpose: thin CLI wrapper that turns one YAML netlink spec into RST documentation.
- Important symbols: `parse_arguments()`, `write_to_rstfile()`, `main()`, and imported `YnlDocGenerator`.
- Dependencies: local `lib.YnlDocGenerator`, `argparse`, `logging`, filesystem checks via `os.path`.
- Integration role: documentation-generation companion to the C generator, with minimal policy of “parse one file, write one output”.
- Risks/study notes: only supports explicit `--output`; mutually exclusive group currently contains only `--input`, so this script is intentionally narrow. Broad exception handling in `main()` hides error types behind warnings and `exit(-1)`.

## `sources/bpf-next/tools/net/ynl/tests/Makefile`
- Purpose: builds and installs YNL selftests, combining compiled C tests, shell wrappers, and helper files.
- Important config: `CFLAGS` includes YNL lib/generated headers and kselftest headers; sanitizer flags are enabled unless `NDEBUG=1`; binaries split across `TEST_GEN_PROGS` and `TEST_GEN_FILES`, shell/python assets in `TEST_PROGS` / `TEST_FILES`.
- Dependencies: `../Makefile.deps`, `../lib/ynl.a`, `../generated/protos.a`, kernel selftest helpers, and per-target extra flags like `CFLAGS_rt-link`.
- Integration role: test harness build glue; `run_tests` executes shell tests, `install` rewrites embedded paths and emits `kselftest-list.txt`.
- Risks/study notes: install-time `sed` rewrites rely on exact variable names in scripts; test execution assumes required kernel features/modules are available. Link targets use generated protocol stubs, so stale generation breaks tests here first.

## `sources/bpf-next/tools/net/ynl/tests/devlink.c`
- Purpose: kselftest exercising generated devlink YNL client code for dump and info-get flows.
- Important symbols: fixture `devlink`, `devlink_get_dump()`, `devlink_info_get_req_alloc()`, generated setters for `bus_name` / `dev_name`, and `_len` / `_count` presence metadata from generated structs.
- Dependencies: `ynl.h`, `kselftest_harness.h`, generated `devlink-user.h`.
- Integration role: validates that generated request allocation/setter helpers, dump iteration, reply parsing, and free helpers all work against a live devlink family.
- Risks/study notes: assumes dump may be empty and explicitly skips; only spot-checks selected reply fields, so malformed optional attrs outside those fields could go unnoticed.

## `sources/bpf-next/tools/net/ynl/tests/devlink.sh`
- Purpose: wrapper to prepare netdevsim state and run the compiled `devlink` test binary.
- Important symbols/config: sources `ynl_nsim_lib.sh`, calls `nsim_setup`, then executes sibling `devlink`.
- Dependencies: bash, `realpath`, shared nsim helper.
- Integration role: ensures device/environment preconditions for the C test.
- Risks/study notes: inherits all netdevsim setup assumptions from `ynl_nsim_lib.sh`; no extra cleanup logic here.

## `sources/bpf-next/tools/net/ynl/tests/ethtool.c`
- Purpose: kselftest covering ethtool dump operations for channels and rings.
- Important symbols: request stack structs `ethtool_channels_get_req_dump` / `ethtool_rings_get_req_dump`, manual `_present.header = 1` to force an empty header nest, dump iteration via `ynl_dump_foreach`.
- Dependencies: `ynl.h`, `<net/if.h>`, kselftest harness, generated `ethtool-user.h`.
- Integration role: checks an important generator/runtime edge case where ethtool requests require an explicitly present but empty nested header.
- Risks/study notes: relies on generated presence bits semantics; if empty-nest handling regresses in codegen or runtime, these tests fail early. Output checks are shallow and mostly presence-based.

## `sources/bpf-next/tools/net/ynl/tests/ethtool.py`
- Purpose: Python CLI “ethtool wannabe” built on the Python YNL stack for interactive get/set operations.
- Important symbols: `args_to_req()`, `do_set()`, `do_get()`, `bits_to_dict()`, `print_field()`, `print_speed()`, and a large `main()` option dispatcher mapping CLI flags to YNL operation names like `eee-get`, `rings-set`, `tsinfo-get`.
- Dependencies: local Python YNL modules (`cli.schema_dir/spec_dir`, `lib.YnlFamily`), `argparse`, `pprint`, `re`, `os`.
- Integration role: exercises Python-side spec loading and request/reply conversion, and serves as a functional test target for `test_ynl_ethtool.sh`.
- Risks/study notes: input conversion is mostly string pass-through in `args_to_req()`, so type coercion is delegated to YNL internals; several set/show paths are `TODO` or “not implemented”. One visible oddity: `--show-ring` calls `channels-get` instead of a rings op, which may be intentional/test-driven or a likely bug candidate.

## `sources/bpf-next/tools/net/ynl/tests/ethtool.sh`
- Purpose: netdevsim-backed wrapper for the compiled `ethtool` C test.
- Important symbols/config: same pattern as other wrappers, `nsim_setup` then run local binary.
- Dependencies: bash and shared nsim helper.
- Integration role: prepares a device topology suitable for ethtool-family tests.
- Risks/study notes: no independent assertions; all behavior is delegated to helper script plus binary.

## `sources/bpf-next/tools/net/ynl/tests/netdev.c`
- Purpose: tests netdev family dump/get/notification handling, plus interoperability with `rt-link` for notification generation.
- Important symbols: `netdev_print_device()`, `veth_create()`, `veth_delete()`, `ynl_subscribe()`, `ynl_ntf_check()`, `ynl_ntf_dequeue()`, generated enum string helpers like `netdev_xdp_act_str()`.
- Dependencies: generated `netdev-user.h` and `rt-link-user.h`, `ynl.h`, `<net/if.h>`, kselftest harness.
- Integration role: validates generated notification wrappers, message parsing into embedded `obj` payloads, and multi-family interaction through a second YNL socket.
- Risks/study notes: notification receipt is timing/order sensitive; code assumes the first dequeued `rt-link` notification after `NLM_F_ECHO` corresponds to the created veth. Output code trusts some fields after only presence checks.

## `sources/bpf-next/tools/net/ynl/tests/ovs.c`
- Purpose: CRUD-style test for the OVS datapath family using generated requests/replies.
- Important symbols: create/get/dump/delete flow via `ovs_datapath_new_req_alloc()`, `ovs_datapath_get_req_alloc()`, generated setters, and teardown cleanup keyed by `dp_name`.
- Dependencies: `ynl.h`, kselftest harness, generated `ovs_datapath-user.h`.
- Integration role: simple end-to-end coverage of create/doit + dump + teardown for a family using fixed header and named datapath attributes.
- Risks/study notes: teardown stores a string literal in `self->dp_name`; safe here because it is never freed, only reused as request input. Assertions focus on object discovery rather than deep field validation.

## `sources/bpf-next/tools/net/ynl/tests/rt-addr.c`
- Purpose: dump test for route-address family, verifying IPv4/IPv6 addresses configured by the wrapper are visible through YNL.
- Important symbols: `rt_addr_print()`, generated request alloc/free, `_hdr.ifa_index`, binary attribute length checks on `address`.
- Dependencies: `ynl.h`, `<arpa/inet.h>`, `<net/if.h>`, generated `rt-addr-user.h`.
- Integration role: validates binary-address parsing and dump iteration against known nsim0 addresses.
- Risks/study notes: test correctness depends on wrapper script configuring exactly the expected addresses and lengths; only validates address bytes, not full attribute sets.

## `sources/bpf-next/tools/net/ynl/tests/rt-addr.sh`
- Purpose: wrapper that prepares nsim state and runs `rt-addr`.
- Important symbols/config: sources shared nsim helper and invokes binary.
- Dependencies: bash, shared helper.
- Integration role: environment bootstrap for the C address dump test.
- Risks/study notes: same shared netdevsim assumptions as other wrappers.

## `sources/bpf-next/tools/net/ynl/tests/rt-link.c`
- Purpose: tests `rt-link` dump plus create/delete/error-reporting for the `netkit` link kind.
- Important symbols: `rt_link_print()`, `netkit_create()`, `netkit_delete()`, generated setters for nested `linkinfo` and submessage-like `data.netkit.policy`, extack validation via `self->ys->err.msg`.
- Dependencies: `ynl.h`, `<arpa/inet.h>`, `<net/if.h>`, kselftest harness, generated `rt-link-user.h`.
- Integration role: exercises nested request building, notification-assisted create flow, nested reply parsing, and user-visible extack path formatting (`bad attribute: .linkinfo.data(netkit).policy`).
- Risks/study notes: `netkit_create()` depends on echo notifications to recover ifindex; if notifications are absent, it returns `0` and the test fails. The extack substring check is intentionally coupled to generator/runtime error-path wording.

## `sources/bpf-next/tools/net/ynl/tests/rt-route.c`
- Purpose: dump test for route entries, verifying expected connected IPv4/IPv6 routes exist.
- Important symbols: `rt_route_print()`, checks on `_hdr.rtm_table`, `_len.dst`, `_len.gateway`, and generated request/dump helpers.
- Dependencies: `ynl.h`, `<arpa/inet.h>`, `<net/if.h>`, generated `rt-route-user.h`.
- Integration role: validates binary route destination parsing and route message header handling for dump replies.
- Risks/study notes: ignores `RT_TABLE_LOCAL`; expected prefixes are hard-coded to match wrapper setup. It does not validate gateway semantics beyond printable formatting.

## `sources/bpf-next/tools/net/ynl/tests/rt-route.sh`
- Purpose: wrapper to set up netdevsim and run `rt-route`.
- Important symbols/config: shared nsim setup followed by binary execution.
- Dependencies: bash, shared helper.
- Integration role: ensures address configuration exists before route dump assertions.
- Risks/study notes: route expectations depend entirely on shared helper’s address setup.

## `sources/bpf-next/tools/net/ynl/tests/tc.c`
- Purpose: exercises TC qdisc and flower filter operations, including indexed-array action encoding and nested option parsing.
- Important symbols: `tc_qdisc_print()`, `flower_print()`, `tc_clsact_add/del()`, `tc_filter_add/del()`, generated setters such as `tc_newtfilter_req_set_options_flower_key_vlan_id()` and raw helper `__tc_newtfilter_req_set_options_flower_act()`.
- Dependencies: `ynl.h`, many Linux TC/UAPI headers, kselftest harness, generated `tc-user.h`.
- Integration role: strong coverage for generator support of fixed headers, nested attrs, optional substructures, indexed arrays, and binary-struct payloads in both requests and replies.
- Risks/study notes: manually zeroes allocated generated request structs with `memset`, implying callers may rely on plain-C layout and not only setter APIs. Action array indexing intentionally skips slot 0 because TC uses 1-based order while YNL indexed arrays are 0-based; that mapping is a subtle ABI edge.

## `sources/bpf-next/tools/net/ynl/tests/test_ynl_cli.sh`
- Purpose: shell-level KTAP test of the Python YNL CLI across several families inside a temporary netns with netdevsim/veth devices.
- Important symbols/config: `ktap_*` helpers, `$ynl` defaulting to `../pyynl/cli.py`, per-family helpers like `cli_netdev_ops()`, `cli_rt_route_ops()`, and JSON request strings passed to `--do` / `--dump`.
- Dependencies: kselftest KTAP helpers, `ip`, `modprobe`, `netdevsim`, bash, CLI family availability from `--list-families`.
- Integration role: broad smoke test for CLI family discovery, request submission, object creation/deletion, and JSON output parsing.
- Risks/study notes: validation is grep-based and shallow; failures can stem from environment, missing family support, or output-format changes. Cleanup is best-effort and some add operations intentionally ignore cleanup errors.

## `sources/bpf-next/tools/net/ynl/tests/test_ynl_ethtool.sh`
- Purpose: KTAP smoke test for the Python `ethtool.py` wrapper in a temporary netns.
- Important symbols/config: `$ynl_ethtool`, test cases for device info, statistics, ring/coalesce/pause/channels operations, and time stamping; shared namespace/netdevsim/veth setup similar to CLI test.
- Dependencies: kselftest KTAP helpers, bash, `ip`, `modprobe`, `netdevsim`, Python wrapper script.
- Integration role: verifies Python ethtool frontend remains functionally usable across several show/set code paths.
- Risks/study notes: output checks are regex-based and permissive; set operations assume the underlying device accepts the chosen values. Uses veth for generic device info because netdevsim lacks some ethtool behaviors.

## `sources/bpf-next/tools/net/ynl/tests/wireguard.c`
- Purpose: standalone demo/test program dumping WireGuard device info and peers.
- Important symbols: `build_request()` chooses `ifindex` vs `ifname`, `print_peer_header()`, `print_allowed_ip()`, `wireguard_get_device_dump()`.
- Dependencies: `ynl.h`, generated `wireguard-user.h`, inet helpers.
- Integration role: example consumer of generated dump APIs for nested multi-value peer/allowed-IP structures.
- Risks/study notes: no kselftest harness or setup; expects a real WireGuard-capable environment. `errno` is read after `strtol()` without resetting to `0`, so prior `errno` state could misclassify numeric parsing.

## `sources/bpf-next/tools/net/ynl/tests/ynl_nsim_lib.sh`
- Purpose: shared shell helper to create/delete a netdevsim device and configure basic IPv4/IPv6 addresses.
- Important symbols/config: `NSIM_ID=1337`, `nsim_setup()`, `nsim_cleanup()`, `trap`, `KSFT_SKIP=4`.
- Dependencies: `modprobe`, `/sys/bus/netdevsim/*`, `udevadm`, `ip`.
- Integration role: common environment bootstrap for multiple YNL shell wrappers.
- Risks/study notes: hard-coded device ID/name can collide with concurrent runs; assumes root privileges and kernel netdevsim support. Errors in device rename or address add abort the whole wrapped test.

## `sources/bpf-next/tools/net/ynl/ynl-regen.sh`
- Purpose: regeneration driver for all previously generated YNL kernel/user/UAPI files under a tree.
- Important symbols/config: `TOOL=.../pyynl/ynl_gen_c.py`, `-f` force flag, `-p` search-root override, `git grep` discovery for files containing `/* YNL-GEN ... */`, and recovery of generator arguments from embedded `YNL-GEN` / `YNL-ARG` comments.
- Dependencies: bash, `git`, `sed`, `realpath`, generator script.
- Integration role: keeps checked-in generated files synchronized with their YAML specs and recorded generation mode/options.
- Risks/study notes: parsing depends on exact comment formatting in generated files; timestamp skip logic (`[ $f -nt ${params[0]} ]`) assumes source spec path in the comment is valid relative to `KDIR`.

## `sources/bpf-next/tools/net/ynl/ynltool/Makefile`
- Purpose: builds and installs the `ynltool` host utility.
- Important config: host `gcc`, `-Wall -Wextra -Werror -O2`, optional ASan/LSan under `DEBUG=1`, include paths to YNL lib/generated headers and UAPI, `SRC_VERSION` captured from top-level `kernelversion`, binary `ynltool`.
- Dependencies: `../Makefile.deps`, `../libynl.a`, libm, generated headers/sources.
- Integration role: build glue for the hand-written C utility layer on top of generated netdev family bindings.
- Risks/study notes: target links `../libynl.a` while tests linked `../lib/ynl.a`; this Makefile expects a specific library layout from the parent build. `install` copies the built filename as-is to `$(bindir)`.

## `sources/bpf-next/tools/net/ynl/ynltool/json_writer.c`
- Purpose: tiny streaming JSON emitter with optional pretty-printing and automatic separator management.
- Important symbols: opaque `struct json_writer`, `jsonw_new/destroy`, `jsonw_start_object/array`, `jsonw_name`, type emitters (`jsonw_uint`, `jsonw_bool`, etc.), and combined field helpers.
- Dependencies: stdio/varargs/assert/malloc/inttypes; public API in `json_writer.h`.
- Integration role: shared output backend for `ynltool` JSON mode, including error output in `main.c`.
- Risks/study notes: `jsonw_puts()` escapes common control characters and quotes/backslashes but not arbitrary non-printable Unicode/control bytes. State machine is simple and assertion-heavy; misuse shows up as depth assertion failures.

## `sources/bpf-next/tools/net/ynl/ynltool/json_writer.h`
- Purpose: public interface for the streaming JSON writer.
- Important symbols: opaque `json_writer_t`, constructors/destructor, pretty/reset controls, primitive emitters, field helpers, container functions, and printf-format annotations for vararg safety.
- Dependencies: standard C headers and consumers like `main.c`, `page-pool.c`, `qstats.c`.
- Integration role: isolates JSON output mechanics from command implementations.
- Risks/study notes: defines but does not use `jsonw_err_handler_fn`; no explicit thread-safety or error-propagation contract is exposed.

## `sources/bpf-next/tools/net/ynl/ynltool/main.c`
- Purpose: top-level CLI dispatcher for `ynltool`, handling global options, help/version, JSON mode, and subcommand routing.
- Important symbols: globals `json_wtr`, `pretty_output`, `json_output`, `cmd_select()`, `is_prefix()`, `detect_common_prefix()`, `p_err()`, `p_info()`, command table for `page-pool` and `qstats`.
- Dependencies: `getopt_long`, `json_writer`, command implementations declared in `main.h`.
- Integration role: common frontend that standardizes plain vs JSON error/output behavior and prefix-based command selection.
- Risks/study notes: prefix matching is permissive by design, so ambiguity must be caught explicitly with `detect_common_prefix()` by subcommands. `do_version()` emits `SRC_VERSION` with `jsonw_printf()` rather than quoted string output, so correctness depends on the macro already expanding to JSON-safe text.

## `sources/bpf-next/tools/net/ynl/ynltool/main.h`
- Purpose: shared declarations/macros for `ynltool` sources.
- Important symbols: argument-walking macros (`NEXT_ARG`, `REQ_ARGS`, etc.), `HELP_SPEC_OPTIONS`, globals for JSON/output state, `struct cmd`, and prototypes for `do_page_pool()` / `do_qstats()`.
- Dependencies: `json_writer.h`, standard libc headers.
- Integration role: centralizes small CLI framework pieces used by each subcommand source.
- Risks/study notes: macros mutate `argc/argv` directly and assume caller-local variables named that way; convenient but easy to misuse.

## `sources/bpf-next/tools/net/ynl/ynltool/page-pool.c`
- Purpose: `ynltool page-pool stats` implementation for listing or aggregating page-pool state from the `netdev` family.
- Important symbols: `struct pp_stat`, `struct pp_stats_array`, `find_ifc()`, `aggregate_device_stats()`, dual plain/JSON printers, and `find_pool_stat_in_list()` for joining pool info with stats by pool ID.
- Dependencies: `ynl.h`, generated `netdev-user.h`, `main.h`, `<net/if.h>`.
- Integration role: higher-level analysis/reporting layer on top of generated `netdev_page_pool_get_dump()` and `netdev_page_pool_stats_get_dump()` APIs.
- Risks/study notes: `find_ifc()` grows the array with `reallocarray()` but never checks for allocation failure before dereferencing; new slots rely on zero-initialized initial allocation and implicit overwrite of only `ifc`. Group-by semantics are command-local (`device` vs per-pool/zombies), not enforced by kernel output.

## `sources/bpf-next/tools/net/ynl/ynltool/qstats.c`
- Purpose: `ynltool qstats` implementation for raw display plus queue-balance and HW-GRO effectiveness analysis.
- Important symbols: global `scope`, `qstats_dump()`, plain/JSON printers for `netdev_qstats_get_list`, analysis helpers `compute_stats()`, `print_balance_stats[_json]()`, and command handlers `do_show()`, `do_balance()`, `do_hw_gro()`.
- Dependencies: `ynl.h`, generated `netdev-user.h`, `main.h`, `<math.h>`, `<net/if.h>`.
- Integration role: analytical consumer of generated netdev queue stats, converting dump replies into per-device/per-queue reports and derived metrics like coefficient of variation and normalized spread.
- Risks/study notes: `scope` is file-global mutable state across commands; fine for one-shot CLI but not reusable as a library. `do_balance()` skips a device/type block if the first queue lacks packet/byte presence, which can hide later active queues if kernel ordering ever changes.

## `sources/bpf-next/tools/objtool/Makefile`
- Purpose: host-tool build system for `objtool`, including optional ORC, KLP, and disassembler support detection.
- Important config: architecture-gated `BUILD_ORC`/`ARCH_HAS_KLP`; feature probes for `libxxhash`, `libelf`, and `libopcodes`; `OBJTOOL_CFLAGS`/`OBJTOOL_LDFLAGS`; separate `libsubcmd` output tree; always built with host compiler/toolchain overrides.
- Dependencies: kernel tool build includes, host pkg-config, `libsubcmd`, `fixdep`, ELF/binutils libraries, generated feature files.
- Integration role: orchestrates a nontrivial host-side binary build with optional capabilities enabled by available libraries and architecture.
- Risks/study notes: many behaviors depend on host library availability and package metadata; silent feature probing can change resulting binary capabilities across environments. Clean rules aggressively remove generated intermediates under `$(OUTPUT)`.
