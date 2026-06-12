# Research: sources/gcc/include/plugin-api.h

## Purpose
This header defines the external linker plugin ABI used by binutils/GCC-style link-time plugins. It describes the handshake between a linker and a plugin, the event hooks a plugin can register, and the callback tables used for symbol, section, and file exchange.

## Important APIs/Data Structures
Core enums include `ld_plugin_status`, `ld_plugin_output_file_type`, `ld_plugin_symbol_kind`, `ld_plugin_symbol_visibility`, `ld_plugin_symbol_type`, `ld_plugin_symbol_section_kind`, `ld_plugin_symbol_resolution`, `ld_plugin_level`, `linker_api_version`, and `ld_plugin_tag`. Main data structures are `ld_plugin_input_file`, `ld_plugin_symbol`, `ld_plugin_section`, and the transfer-vector entry `struct ld_plugin_tv`.

The important function-pointer types are the plugin hooks (`ld_plugin_claim_file_handler`, `_v2`, `ld_plugin_all_symbols_read_handler`, `ld_plugin_cleanup_handler`, `ld_plugin_new_input_handler`) and the linker services exposed through transfer-vector tags, such as registering hooks, adding symbols, fetching symbol resolution info, mapping files/views, querying section metadata, ordering sections, creating unique segments, and negotiating API versions. `ld_plugin_onload` is the plugin entry point.

## Control Flow
The lifecycle starts when the linker calls the plugin's `onload` entry with a transfer vector. The plugin scans `tv_tag` entries, captures service callbacks, optionally negotiates `linker_api_version`, and registers handlers. During linking, the linker invokes claim-file hooks first, then symbol-read hooks, then cleanup. Claim handlers can inspect sections and views and decide whether they own a file; later hooks can add symbols, reorder sections, or react to newly added inputs.

## Dependencies
The file depends on fixed-width integer support, `sys/types.h`, and platform endianness detection. Endianness matters directly because `struct ld_plugin_symbol` overlays several byte-sized ABI fields in architecture-dependent order.

## Integration Points
This header is the contract between independently built linker and plugin binaries. It integrates with LTO-style pipelines, object-file inspection, linker diagnostics through `ld_plugin_message`, and section-layout control through ordering and unique-segment callbacks.

## Risks
ABI correctness is the main risk. Endianness misdetection breaks `ld_plugin_symbol` field interpretation. Many callbacks are only valid during specific phases, and the comments impose temporal restrictions such as "claim_file handler only" for several section queries. Plugins must also manage ownership correctly for returned buffers like section names and must tolerate differing linker API levels and optional transfer-vector entries.

## Test/Build Signals
The header encodes versioning signals in both `LD_PLUGIN_API_VERSION` and `linker_api_version`, plus the large `ld_plugin_tag` space. Support for newer hook variants (`*_v2`, `GET_SYMBOLS_V3`, `ADD_SYMBOLS_V2`, API negotiation) is a clear build-compatibility signal. The detailed comments around phase-specific callbacks also provide direct test scenarios for plugin/linker integration.
