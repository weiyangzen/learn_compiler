# Research: sources/distcc/src/zeroconf.h

## Purpose
Declares the public Zeroconf-facing distcc API: discovery of compatible hosts, registration hooks, compiler identity helpers, and the DNS-SD service type constant.

## Important APIs/Data Structures
- `dcc_zeroconf_add_hosts(...)` appends discovered hosts into distcc's parsed host list.
- `dcc_zeroconf_register()` / `dcc_zeroconf_unregister()` expose service advertisement lifecycle hooks.
- `dcc_get_gcc_version()` and `dcc_get_gcc_machine()` normalize compiler identity into strings.
- `dcc_make_dnssd_subtype()` composes a subtype string from version and machine.
- `DCC_DNS_SERVICE_TYPE` is the shared `_distcc._tcp` DNS-SD type constant.

## Control Flow
- The header itself has no executable flow; it defines the contract consumed by `zeroconf.c` and any publisher-side implementation.
- Discovery code uses the version/machine helpers to derive a subtype before Avahi browsing.

## Dependencies
- Includes `<inttypes.h>` for `uint16_t`.
- Depends on distcc types such as `struct dcc_hostdef`, declared elsewhere in the source tree.

## Integration Points
- Bridges distcc scheduler/host parsing code with Zeroconf discovery and service advertisement.
- Establishes a single service type constant so browser and publisher code remain aligned.

## Risks
- The header exposes opaque `void *` registration handles, so misuse by callers can only be caught at runtime.
- Because `struct dcc_hostdef` is external, API consumers need matching include order and type definitions.

## Test/Build Signals
- `zeroconf.c` includes this header directly, so build breakage here would be immediate for the Zeroconf compilation unit.
- No dedicated tests in the listed subset exercise the declarations in isolation; coverage is by compilation and any higher-level distcc runtime paths.
