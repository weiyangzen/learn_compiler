## `sources/bpf-next/tools/usb/ffs-test.c`
**Purpose:** standalone FunctionFS test gadget exercising ep0/events plus bulk IN/OUT endpoints. **Important symbols:** static `descriptors`/`strings` blobs, `descs_to_legacy()` v2-to-legacy fallback, `threads[]` for `ep0`/`ep1`/`ep2`, pattern handlers `fill_in_buf()` and `empty_out_buf()`. **Dependencies/integration:** uses `functionfs.h`, raw endpoint files (`ep0`, `ep1`, `ep2`), pthreads, and FunctionFS FIFO ioctls. **Risks/study notes:** `legacy_descriptors = argc > 2 && !strcmp(argv[1], "-l")` likely misses the simple `ffs-test -l` case; write/read wrappers do not handle partial I/O; event handling is diagnostic only and setup requests are printed, not answered.

## `sources/bpf-next/tools/usb/hcd-tests.sh`
**Purpose:** long-running shell driver for `testusb`, cycling through usbtest cases to stress HCD behavior. **Important symbols:** `TYPES`, `COUNT`, `BUFLEN`, `do_test()`, `check_config()`, infinite `while : true` loop with per-test tuning. **Dependencies/integration:** assumes local `./testusb`, usbtest-capable firmware/configurations, and optional `DEVICE` env var. **Risks/study notes:** shebang is `/bin/sh` but the script uses `declare -i`, which is not POSIX; it loops forever and exits on first failure, so it is a stress harness, not a summary runner.

## `sources/bpf-next/tools/usb/p9_fwd.py`
**Purpose:** forwards 9PFS traffic between a USB gadget interface and a TCP 9p server. **Important symbols:** `path_from_usb_dev()`, `Forwarder` with `c2s()`/`s2c()`, `list_usb()`, `connect()`, custom `TRACE` logging level, stats counters. **Dependencies/integration:** relies on `pyusb`, sysfs lookups, a gadget interface identified by class/subclass/protocol `0xFF/0xFF/0x09`, and a TCP server defaulting to `127.0.0.1:564`. **Risks/study notes:** `socket.send()` is used instead of `sendall()`, so partial sends are not handled; `recv(4)` assumes a full 4-byte header arrives at once; the sysfs path in `try_get_usb_str()` is address-based and brittle relative to normal USB topology names.

## `sources/bpf-next/tools/usb/testusb.c`
**Purpose:** userspace front-end for kernel usbtest ioctls, with device discovery and optional multithreaded execution across devices. **Important symbols:** local `struct usbtest_param`, `USBTEST_REQUEST`, descriptor scanners `testdev_ifnum()`/`testdev_ffs_ifnum()`, device list `struct testdev`, `handle_testdev()`, CLI parsing in `main()`. **Dependencies/integration:** talks to `/dev/bus/usb/*/*` via `USBDEVFS_IOCTL` and `USBDEVFS_GET_SPEED`, scans devices with `ftw()`, and recognizes known VID/PID pairs including FunctionFS gadgets. **Risks/study notes:** pthread APIs are checked with `< 0` even though they return positive error codes; descriptor matching is heuristic and configuration-agnostic; allocated `testdev` entries are never freed, which is acceptable for a short-lived tool but worth noting.

## `sources/bpf-next/tools/usb/usbip/Makefile.am`
**Purpose:** top-level Automake entry for usbip userspace utilities and library. **Important symbols/configuration:** `SUBDIRS := libsrc src`, exported headers under `@includedir@/usbip`, manpages `usbip.8` and `usbipd.8`. **Dependencies/integration:** drives recursive builds of the library and binaries. **Risks/study notes:** very small file; the installed public headers define the library’s external C surface.

## `sources/bpf-next/tools/usb/usbip/autogen.sh`
**Purpose:** bootstrap script for generating autotools files. **Important symbols/configuration:** final action is `autoreconf -i -f -v`; older explicit autotools commands are commented out. **Dependencies/integration:** requires autotools toolchain. **Risks/study notes:** `-x` shell tracing makes runs verbose; this is developer/bootstrap tooling only.

## `sources/bpf-next/tools/usb/usbip/cleanup.sh`
**Purpose:** removes autotools-generated build artifacts. **Important symbols/configuration:** optional `make distclean`, then `rm -vRf` over a fixed `FILES` list. **Dependencies/integration:** assumes a standard in-tree autotools layout. **Risks/study notes:** blunt cleanup script; safe for generated files listed here, but it is not selective beyond that list.

## `sources/bpf-next/tools/usb/usbip/configure.ac`
**Purpose:** autotools configuration for `usbip-utils`. **Important symbols/configuration:** `USBIP_VERSION`, `LIBUSBIP_VERSION`, `EXTRA_CFLAGS="-Wall -Werror -Wextra -std=gnu99"`, required `libudev`, optional `libwrap`, configurable `USBIDS_DIR`, optional `_FORTIFY_SOURCE`. **Dependencies/integration:** emits `Makefile`, `libsrc/Makefile`, `src/Makefile`, and `config.h`; build depends on libudev and optionally TCP wrappers. **Risks/study notes:** uses older autoconf idioms such as `AC_TRY_LINK`; `-Werror` can make old/new compiler differences build-breaking.

## `sources/bpf-next/tools/usb/usbip/libsrc/Makefile.am`
**Purpose:** builds shared library `libusbip.la`. **Important symbols/configuration:** injects `USBIDS_FILE` CPP macro from `@USBIDS_DIR@`, uses `@EXTRA_CFLAGS@`, sets libtool `-version-info`, lists all library sources. **Dependencies/integration:** library is the common implementation used by `usbip` and `usbipd`. **Risks/study notes:** build-time `USBIDS_FILE` wiring is important because many user-facing listings depend on it.

## `sources/bpf-next/tools/usb/usbip/libsrc/list.h`
**Purpose:** stripped-down Linux-kernel-style intrusive doubly linked list for userspace code. **Important symbols:** `struct list_head`, `LIST_HEAD_INIT`, `INIT_LIST_HEAD`, `list_add`, `list_del`, `list_entry`, `list_for_each`, `list_for_each_safe`, `container_of`. **Dependencies/integration:** used by usbip exported-device lists. **Risks/study notes:** relies on GNU `typeof` statement expressions; there is no `list_empty()` helper here, and deleted entries are poisoned, so use-after-delete bugs stay possible if callers ignore invariants.

## `sources/bpf-next/tools/usb/usbip/libsrc/names.c`
**Purpose:** parses a `usb.ids`-style database into hash tables for vendor/product/class naming. **Important symbols:** per-type structs (`vendor`, `product`, `class`, `subclass`, `protocol`), fixed-size hash tables, `names_*()` lookup functions, pool allocator `my_malloc()`, parser `parse()`. **Dependencies/integration:** consumed through `usbip_common.c` for pretty-printing devices and interfaces. **Risks/study notes:** `names_free()` frees pooled memory but does not reset global hash-table heads or `pool_head`, so re-init/use-after-free scenarios are unsafe; parser is format-specific and line-buffer-limited.

## `sources/bpf-next/tools/usb/usbip/libsrc/names.h`
**Purpose:** public declarations for the USB name lookup/parser layer. **Important symbols:** `names_vendor`, `names_product`, `names_class`, `names_subclass`, `names_protocol`, `names_init`, `names_free`. **Dependencies/integration:** included by `usbip_common.c` and other library clients. **Risks/study notes:** API is global-state based; callers must manage `names_init()`/`names_free()` sequencing carefully.

## `sources/bpf-next/tools/usb/usbip/libsrc/sysfs_utils.c`
**Purpose:** minimal helper for writing sysfs attributes. **Important symbols:** `write_sysfs_attribute(attr_path, new_value, len)`. **Dependencies/integration:** used by bind/unbind, export, attach/detach paths across usbip tools. **Risks/study notes:** does not retry or validate short writes; logging is debug-only and error detail is coarse.

## `sources/bpf-next/tools/usb/usbip/libsrc/sysfs_utils.h`
**Purpose:** declaration for the sysfs write helper. **Important symbols:** `write_sysfs_attribute()`. **Dependencies/integration:** shared utility header for both library and CLI code. **Risks/study notes:** intentionally tiny surface area.

## `sources/bpf-next/tools/usb/usbip/libsrc/usbip_common.c`
**Purpose:** common usbip library logic for status/speed strings, libudev attribute reads, and human-readable naming. **Important symbols:** global logging flags, `usbip_status_string()`, `usbip_speed_string()`, `dump_usb_device()`, `dump_usb_interface()`, `read_attr_value()`, `read_attr_speed()`, `read_usb_device()`, `read_usb_interface()`, `usbip_names_get_*()`. **Dependencies/integration:** depends on libudev, `usb.ids` parser, and shared structs from `usbip_common.h`. **Risks/study notes:** absent or unparsable sysfs attributes often collapse to `0`, so “missing” and “real zero” are conflated; `udev_context` is an external global shared across modules.

## `sources/bpf-next/tools/usb/usbip/libsrc/usbip_common.h`
**Purpose:** central shared header for usbip userspace structs, constants, logging macros, and common helpers. **Important symbols/configuration:** path constants, driver names, protocol status codes, `struct usbip_usb_device`, `struct usbip_usb_interface`, `err/info/dbg` macros, `USBIDS_FILE`/`VHCI_STATE_PATH` defaults. **Dependencies/integration:** included nearly everywhere in usbip code. **Risks/study notes:** logging macros depend on global mutable flags; ABI-relevant packed structs must stay aligned with protocol/kernel expectations.

## `sources/bpf-next/tools/usb/usbip/libsrc/usbip_device_driver.c`
**Purpose:** usbip backend for virtual UDC/device mode, exposing gadgets bound to `usbip-vudc`. **Important symbols:** `read_usb_vudc_device()`, `is_my_device()` via `USB_UDC_NAME`, `device_driver` vtable. **Dependencies/integration:** plugs into the generic host-driver abstraction but enumerates `udc` subsystem devices and reads `dev_desc` plus `current_speed`. **Risks/study notes:** interface enumeration is intentionally absent for vUDC; descriptor file reads assume the sysfs-provided blob layout matches `struct usb_device_descriptor`.

## `sources/bpf-next/tools/usb/usbip/libsrc/usbip_device_driver.h`
**Purpose:** declaration of the device-mode backend instance. **Important symbols:** `extern struct usbip_host_driver device_driver;`. **Dependencies/integration:** selected by `usbipd --device`. **Risks/study notes:** small adapter header only.

## `sources/bpf-next/tools/usb/usbip/libsrc/usbip_host_common.c`
**Purpose:** shared implementation for discovering/exporting usbip-capable devices through libudev and sysfs. **Important symbols:** `read_attr_usbip_status()`, `usbip_exported_device_new()`, `refresh_exported_devices()`, `usbip_generic_driver_open()/close()/refresh_device_list()`, `usbip_export_device()`, `usbip_generic_get_device()`. **Dependencies/integration:** underpins both physical-host and vUDC backends via `usbip_host_driver_ops`. **Risks/study notes:** several libudev objects are not obviously unref’d on success paths (`edev->sudev`, temporary enumerated `dev`), so there are lifetime leaks; interface-read failures are ignored during population.

## `sources/bpf-next/tools/usb/usbip/libsrc/usbip_host_common.h`
**Purpose:** shared host-backend abstraction for usbip device discovery/export. **Important symbols:** `struct usbip_host_driver_ops`, `struct usbip_host_driver`, `struct usbip_exported_device`, inline wrappers `usbip_driver_open()` etc. **Dependencies/integration:** used by `host_driver`, `device_driver`, and `usbipd`. **Risks/study notes:** flexible-array `uinf[]` means allocation size must match `bNumInterfaces`; callers rely on backend vtable completeness.

## `sources/bpf-next/tools/usb/usbip/libsrc/usbip_host_driver.c`
**Purpose:** backend binding for real USB host devices using the `usbip-host` kernel driver. **Important symbols:** `is_my_device()` via `udev_device_get_driver()`, `usbip_host_driver_open()`, exported `host_driver`. **Dependencies/integration:** enumerates the `usb` subsystem and delegates the heavy lifting to generic host-common helpers. **Risks/study notes:** thin glue layer; availability depends on kernel modules being loaded and devices already bound.

## `sources/bpf-next/tools/usb/usbip/libsrc/usbip_host_driver.h`
**Purpose:** declaration of the physical-host backend instance. **Important symbols:** `extern struct usbip_host_driver host_driver;`. **Dependencies/integration:** default backend for `usbipd`. **Risks/study notes:** no logic here.

## `sources/bpf-next/tools/usb/usbip/libsrc/vhci_driver.c`
**Purpose:** manages the client-side virtual host controller (`vhci_hcd`) state, imported device list, and attach/detach sysfs writes. **Important symbols:** globals `vhci_driver` and `udev_context`, `parse_status()`, `refresh_imported_device_list()`, `usbip_vhci_driver_open()/close()`, `usbip_vhci_get_free_port()`, `usbip_vhci_attach_device2()`, `usbip_vhci_detach_device()`, `usbip_vhci_imported_device_dump()`. **Dependencies/integration:** reads vhci sysfs attributes, per-port state files under `VHCI_STATE_PATH`, and uses common usb-device decoding/name formatting. **Risks/study notes:** protocol/sysfs parsing is text-format fragile; legacy `usbip_vhci_attach_device()` truncates bus/device numbers to `uint8_t`; several format strings and integer widths are narrow relative to stored values.

## `sources/bpf-next/tools/usb/usbip/libsrc/vhci_driver.h`
**Purpose:** declarations and structs for client-side vhci management. **Important symbols:** `enum hub_speed`, `struct usbip_imported_device`, `struct usbip_vhci_driver`, open/refresh/attach/detach APIs. **Dependencies/integration:** used by `usbip attach`, `detach`, and `port`. **Risks/study notes:** packed state here must stay consistent with what `vhci_driver.c` populates from sysfs.

## `sources/bpf-next/tools/usb/usbip/src/Makefile.am`
**Purpose:** builds the `usbip` and `usbipd` binaries against `libusbip`. **Important symbols/configuration:** includes `libsrc`, injects `USBIDS_FILE`, links `libusbip.la`, lists CLI and daemon source sets. **Dependencies/integration:** the executable layer depends entirely on the shared library plus small command modules. **Risks/study notes:** `usbip_network.c` is shared by client and daemon, so protocol changes affect both.

## `sources/bpf-next/tools/usb/usbip/src/usbip.c`
**Purpose:** top-level `usbip` CLI dispatcher. **Important symbols:** `struct command`, `cmds[]`, global option parsing for `--debug`, `--log`, `--tcp-port`, helpers `usbip_help()` and `usbip_version()`. **Dependencies/integration:** hands off to subcommand implementations declared in `usbip.h`. **Risks/study notes:** centralized dispatch is straightforward; global logging/port side effects happen before subcommand selection.

## `sources/bpf-next/tools/usb/usbip/src/usbip.h`
**Purpose:** subcommand interface header for the `usbip` CLI. **Important symbols:** prototypes for `attach`, `detach`, `list`, `bind`, `unbind`, `port`, plus per-command usage functions. **Dependencies/integration:** includes generated `config.h` when present. **Risks/study notes:** small coordination header only.

## `sources/bpf-next/tools/usb/usbip/src/usbip_attach.c`
**Purpose:** client-side implementation of `usbip attach`, importing a remote device and attaching it to local `vhci_hcd`. **Important symbols:** `record_connection()`, `import_device()`, `query_import_device()`, `attach_device()`, CLI parsing for `-r/-b/-d`. **Dependencies/integration:** uses usbip network PDUs, vhci attach helpers, and writes per-port state files under `VHCI_STATE_PATH`. **Risks/study notes:** `--device` and `--busid` are treated as synonyms in this code path; attach state is recorded after import, so failure there leaves an attached device without userspace bookkeeping.

## `sources/bpf-next/tools/usb/usbip/src/usbip_bind.c`
**Purpose:** binds a local physical USB device to the `usbip-host` kernel driver. **Important symbols:** `bind_usbip()`, `unbind_other()`, `bind_device()`, use of `modify_match_busid()`. **Dependencies/integration:** talks to sysfs driver bind/unbind files and libudev for device lookup/driver checks. **Risks/study notes:** unbind/bind sequence is operationally sensitive; some libudev object lifetimes are not cleaned up carefully; the code explicitly rejects hub devices and vhci-backed devices to avoid nonsense/bind loops.

## `sources/bpf-next/tools/usb/usbip/src/usbip_detach.c`
**Purpose:** detaches an imported USB/IP device from a local vhci port. **Important symbols:** `detach_port()`, CLI parsing for `-p/--port`. **Dependencies/integration:** opens vhci state via `usbip_vhci_driver_open()`, removes state files in `VHCI_STATE_PATH`, then writes the vhci `detach` sysfs attribute. **Risks/study notes:** it removes the per-port file and then `rmdir`s the state directory unconditionally, which is simplistic if multiple ports are active.

## `sources/bpf-next/tools/usb/usbip/src/usbip_list.c`
**Purpose:** implements `usbip list` for remote exportable devices, local physical devices, and local vUDC gadgets. **Important symbols:** `get_exported_devices()`, `list_exported_devices()`, `list_devices()`, `list_gadget_devices()`, parsable/non-parsable printers. **Dependencies/integration:** uses network PDUs, libudev enumeration, and USB IDs naming. **Risks/study notes:** gadget listing has an obvious bug where `idProduct_buf` is filled from `idVendor`; gadget name lookup double-applies endianness on host-order values; local listing is stricter than `read_attr_value()` and may reject unconfigured devices.

## `sources/bpf-next/tools/usb/usbip/src/usbip_network.c`
**Purpose:** common network/protocol transport helpers for usbip client and daemon. **Important symbols:** globals `usbip_port`/`usbip_port_string`, endian packers, `usbip_net_send/recv`, op-common pack/unpack, TCP socket option helpers, `usbip_net_tcp_connect()`. **Dependencies/integration:** defines the userspace side of the usbip wire framing used by `usbip` and `usbipd`. **Risks/study notes:** `usbip_net_xmit()` does not retry on `EINTR`; `usbip_setup_port_number()` validates but leaves previous values in place on parse errors; `usbip_net_tcp_connect()` incorrectly tests `getaddrinfo()` with `ret < 0`, which can miss normal positive error returns.

## `sources/bpf-next/tools/usb/usbip/src/usbip_network.h`
**Purpose:** usbip protocol definitions and transport declarations. **Important symbols:** `struct op_common`, opcode constants, request/reply structs for import/export/devlist/devinfo/crypkey, `PACK_OP_*` macros, transport function prototypes. **Dependencies/integration:** shared ABI surface between client and daemon; packed structs matter for compatibility. **Risks/study notes:** many PDU structs intentionally omit flexible trailing interface arrays in comments, so call sites must know exact framing rules.

## `sources/bpf-next/tools/usb/usbip/src/usbip_port.c`
**Purpose:** implements `usbip port` to show imported devices on the local vhci controller. **Important symbols:** `list_imported_devices()`, `usbip_port_show()`. **Dependencies/integration:** initializes USB IDs, opens vhci driver state, then formats each imported device via `usbip_vhci_imported_device_dump()`. **Risks/study notes:** simple orchestration layer; failure anywhere aborts the whole listing.

## `sources/bpf-next/tools/usb/usbip/src/usbip_unbind.c`
**Purpose:** unbinds a device from `usbip-host` and triggers reprobe. **Important symbols:** `unbind_device()`, sysfs `unbind` and `rebind` attribute writes, `modify_match_busid(busid, 0)`. **Dependencies/integration:** uses libudev for existence/driver checks and sysfs helpers for control. **Risks/study notes:** the `snprintf()` for `rebind_attr_path` uses `sizeof(unbind_attr_path)` instead of its own array, harmless here because sizes match but easy to regress.

## `sources/bpf-next/tools/usb/usbip/src/usbipd.c`
**Purpose:** usbip daemon serving exportable devices over TCP, with optional device/vUDC mode. **Important symbols:** global `driver`, request handlers `recv_request_devlist()`/`recv_request_import()`, `recv_pdu()`, accept/fork loop `process_request()`, address setup `listen_all_addrinfo()`, `do_standalone_mode()`, CLI parsing including `--device`, `--daemon`, `--pid`, IPv4/IPv6 selection. **Dependencies/integration:** combines network helpers with either `host_driver` or `device_driver`, optional libwrap access control, and syslog/stderr logging. **Risks/study notes:** daemon forks one child per accepted connection and only handles a single request per child; negative `ppoll()` results terminate the main loop broadly, including signal interruptions.

## `sources/bpf-next/tools/usb/usbip/src/utils.c`
**Purpose:** helper for updating the `usbip-host` driver’s `match_busid` filter. **Important symbols:** `modify_match_busid(busid, add)`. **Dependencies/integration:** used by bind/unbind flows before touching sysfs bind state. **Risks/study notes:** command buffer is small but sized to `SYSFS_BUS_ID_SIZE + 4`, matching `add ` / `del ` prefixes only.

## `sources/bpf-next/tools/usb/usbip/src/utils.h`
**Purpose:** declaration for `modify_match_busid()`. **Important symbols:** single prototype. **Dependencies/integration:** included by bind/unbind code. **Risks/study notes:** trivial header.

## `sources/bpf-next/tools/usb/usbip/vudc/vudc_server_example.sh`
**Purpose:** example workflow for creating a configfs gadget, binding it to `usbip-vudc`, and serving it with `usbipd --device`. **Important symbols/configuration:** configfs paths, `GADGET_NAME`, VID/PID defaults, `usbip-vudc.0`, background `usbipd --device`. **Dependencies/integration:** assumes configfs, `usbip-vudc` kernel module, and a client using `usbip list`/`attach`. **Risks/study notes:** no cleanup path, hard-coded gadget name and instance, and direct sysfs writes make it an operational example rather than a safe reusable tool.

## `sources/bpf-next/tools/verification/rv/Makefile`
**Purpose:** kernel-tools build file for the `rv` userspace tool. **Important symbols/configuration:** `RV`, `RV_IN`, feature tests for `libtraceevent` and `libtracefs`, inclusion of tool-build infrastructure, `static` target, config gating via `NON_CONFIG_TARGETS`. **Dependencies/integration:** fits the standard kernel `tools/` build system and emits `rv` plus optional `rv-static`. **Risks/study notes:** feature/config includes are conditional on target selection, so build behavior depends on invocation context.

## `sources/bpf-next/tools/verification/rv/include/in_kernel.h`
**Purpose:** interface to in-kernel monitor control code. **Important symbols:** `ikm_list_monitors()`, `ikm_run_monitor()`. **Dependencies/integration:** consumed by `rv.c`. **Risks/study notes:** intentionally narrow API.

## `sources/bpf-next/tools/verification/rv/include/rv.h`
**Purpose:** shared RV tool definitions. **Important symbols:** `MAX_DESCRIPTION`, `MAX_DA_NAME_LEN`, `struct monitor`, `should_stop()`. **Dependencies/integration:** used across monitor listing/running and trace helpers. **Risks/study notes:** `struct monitor` is a fixed-size transport struct; names/descriptions longer than limits will be truncated by callers.

## `sources/bpf-next/tools/verification/rv/include/trace.h`
**Purpose:** trace-instance wrapper API around `tracefs`/`traceevent`. **Important symbols:** `struct trace_instance`, `trace_instance_init()`, `trace_instance_start()`, `trace_instance_destroy()`, `collect_registered_events()`. **Dependencies/integration:** used by in-kernel monitor runtime. **Risks/study notes:** wraps opaque library types; callers own lifecycle correctness.

## `sources/bpf-next/tools/verification/rv/include/utils.h`
**Purpose:** shared logging/debug declarations for the RV tool. **Important symbols:** `MAX_PATH`, `debug_msg()`, `err_msg()`, global `config_debug`. **Dependencies/integration:** used heavily by `in_kernel.c` and trace helpers. **Risks/study notes:** global debug flag makes behavior process-wide.

## `sources/bpf-next/tools/verification/rv/src/in_kernel.c`
**Purpose:** core userspace control plane for in-kernel RV monitors: discovery, enable/disable, reactor switching, and optional live trace consumption. **Important symbols:** global config flags (`config_has_id`, `config_is_container`, `config_my_pid`, `config_trace`, reactors), monitor lookup helpers `__ikm_read_enable()` and `__ikm_find_monitor_name()`, descriptor/reactor helpers, trace callbacks `ikm_event_handler()`/`ikm_error_handler()`, `ikm_list_monitors()`, `ikm_run_monitor()`. **Dependencies/integration:** built on `tracefs` and `tep` APIs, reading `rv/*` tracefs files and enabling monitor event streams. **Risks/study notes:** matching monitor names with `strstr()` can accept partial names; several string operations assume delimiters exist (`strstr(desc, "\n")`, etc.); global config is not reset between runs; there is at least one visible format-string bug (`%d` used for `curr` pointer in an error path).

## `sources/bpf-next/tools/verification/rv/src/rv.c`
**Purpose:** top-level CLI for the `rv` tool with `list` and `mon` subcommands. **Important symbols:** `stop_session`, signal handler `stop_rv()`, `should_stop()`, `rv_list()`, `rv_mon()`, `usage()`, `main()`. **Dependencies/integration:** delegates monitor control to `in_kernel.c` and tracing helpers; requires root. **Risks/study notes:** command handlers exit directly rather than returning, so this file is a dispatcher, not a library-style API.

## `sources/bpf-next/tools/verification/rv/src/trace.c`
**Purpose:** lifecycle and event-collection helpers for tracefs-backed RV trace instances. **Important symbols:** `create_instance()`, `destroy_instance()`, `collect_registered_events()`, `trace_instance_init()`, `trace_instance_start()`, `trace_instance_destroy()`. **Dependencies/integration:** wraps `tracefs_instance_*`, `tracefs_local_events()`, and `tep` sequencing for `in_kernel.c`. **Risks/study notes:** `trace_instance_start()` exists but visible callers mostly call `tracefs_trace_on()` directly; stop behavior relies on `should_stop()` being polled on each event pass.

## `sources/bpf-next/tools/verification/rv/src/utils.c`
**Purpose:** stderr logging helpers for the RV tool. **Important symbols:** `config_debug`, `err_msg()`, `debug_msg()`, `MAX_MSG_LENGTH`. **Dependencies/integration:** shared by monitor and trace code. **Risks/study notes:** messages are formatted into fixed 1 KiB buffers and silently truncated if longer.

## `sources/bpf-next/tools/verification/rvgen/Makefile`
**Purpose:** install script for the Python-based `rvgen` generator and its templates. **Important symbols/configuration:** install paths `bindir`, `mandir`, `srcdir`, `PYLIB`, copying of Python modules plus `dot2c` and `rvgen` entrypoints. **Dependencies/integration:** deploys the generator as a Python package-like tree plus executable scripts. **Risks/study notes:** install-only Makefile with no build/test step; visible install list does not mention an `__init__.py`, so packaging relies on namespace/package behavior outside this file.

## `sources/bpf-next/tools/verification/rvgen/__main__.py`
**Purpose:** CLI entrypoint for generating RV monitors or containers from DOT/LTL specs. **Important symbols:** argparse setup with global `--description`/`--auto_patch`, subcommands `monitor` and `container`, dispatch to `da2k`, `ha2k`, `ltl2k`, or `Container`, final checklist printing. **Dependencies/integration:** imports generator classes from the `rvgen` package and can patch a kernel tree in place. **Risks/study notes:** `--auto_patch` is intentionally mutating; input validation is mostly delegated to downstream generators and exceptions.

## `sources/bpf-next/tools/verification/rvgen/rvgen/automata.py`
**Purpose:** parses DOT automata into structured state/event/constraint data for code generation. **Important symbols:** `AutomataError`, key types `_StateConstraintKey`/`_EventConstraintKey`, regexes `constraint_rule` and `constraint_reset`, parsing pipeline in `__init__`, matrix builder `__create_matrix()`, start-event analysis `__store_init_events()`. **Dependencies/integration:** base class for `dot2c` and `dot2k`. **Risks/study notes:** parser is intentionally format-constrained and split-based, so noncanonical DOT layout or quoting can break it; global assumptions such as one initial state and limited constraint forms are hard-coded.

## `sources/bpf-next/tools/verification/rvgen/rvgen/container.py`
**Purpose:** generator subclass for RV monitor containers rather than individual monitors. **Important symbols:** `Container`, `template_dir = "container"`, `fill_model_h()`, overridden `fill_kconfig_tooltip()`. **Dependencies/integration:** extends `generator.RVGenerator` and reuses template/auto-patch machinery. **Risks/study notes:** mostly a light specialization; auto-patching still uses naive marker replacement from the base class.

## `sources/bpf-next/tools/verification/rvgen/rvgen/dot2c.py`
**Purpose:** converts parsed automata into C enums, tables, and a static automaton descriptor. **Important symbols:** `Dot2c`, enum/struct naming fields, `format_*` emitters, `get_minimun_type()`, `format_model()`, `print_model_classic()`. **Dependencies/integration:** builds directly on `Automata` and is reused by kernel-oriented generators. **Risks/study notes:** generated identifiers come straight from parsed model names/events and therefore assume valid/sanitized C identifiers upstream; emitted table size and chosen integer type are state-count dependent.

## `sources/bpf-next/tools/verification/rvgen/rvgen/dot2k.py`
**Purpose:** kernel monitor generator layered on `Dot2c`, emitting monitor skeletons, tracepoint hooks, and hybrid-automata helpers. **Important symbols:** `dot2k`, subclasses `da2k` and `ha2k`, monitor-type helpers, tracepoint skeleton generation, hybrid constraint parsing and code emission in `ha2k`. **Dependencies/integration:** combines `Monitor` templates with parsed automata to generate kernel RV monitor sources. **Risks/study notes:** the visible `ha2k` code contains multiple malformed f-strings using nested double quotes like `{rule["env"]}`, which makes this file syntactically invalid as written; many generated sections intentionally contain `XXX` placeholders and are not production-complete without manual edits.

## `sources/bpf-next/tools/verification/rvgen/rvgen/generator.py`
**Purpose:** abstract template-driven file generator and optional in-place kernel-tree patcher. **Important symbols:** `RVGenerator` base, `Monitor` subclass, template loading, `fill_main_c()`, `fill_kconfig()`, `_patch_file()`, tooltips for trace/Kconfig/Makefile integration, `print_files()`. **Dependencies/integration:** underlies both container and monitor generators and knows how to locate `kernel/trace/rv`. **Risks/study notes:** auto-patching is simple string replacement with no idempotence checks beyond markers, so repeated runs can duplicate lines; constructors use mutable default dict arguments, a mild Python smell even though this code does not visibly mutate them.
