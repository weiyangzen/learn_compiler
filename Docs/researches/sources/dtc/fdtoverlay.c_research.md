# Research: sources/dtc/fdtoverlay.c

## Purpose
`fdtoverlay` is a small CLI wrapper around `libfdt` overlay support. It reads one base DTB plus one or more overlay DTBO blobs, applies them in sequence, packs the result, and writes a new blob.

## Important APIs/Data Structures
- `apply_one()` copies both base and overlay blobs before calling `fdt_overlay_apply()`, because failed overlay application can corrupt both inputs.
- `do_fdtoverlay()` owns file I/O via `utilfdt_read()` / `utilfdt_write()`, validates `fdt_totalsize()`, and applies overlays in order.
- Global `verbose` toggles simple progress printing.

## Control Flow
`main()` parses `-i`, `-o`, and `-v`, then passes the remaining positional arguments as overlay paths. `do_fdtoverlay()` reads the base, reads all overlays, initializes the working size from the base totalsize, and calls `apply_one()` once per overlay. `apply_one()` loops on `-FDT_ERR_NOSPACE`, grows the scratch buffer in `BUF_INCREMENT` chunks, retries `fdt_open_into()`, then calls `fdt_overlay_apply()`. After all overlays succeed, the blob is packed and written out.

## Dependencies
The file depends on the public `libfdt` API for buffer growth, path lookup, packing, overlay application, and error strings. It also depends on project-local helpers from `util.h` such as `utilfdt_read()`, `utilfdt_write()`, `xmalloc()`, and `xrealloc()`.

## Integration Points
This file is one of the standalone DTC utilities built from the top-level Meson file. Its behavior is directly coupled to `sources/dtc/libfdt/fdt_overlay.c`, since that library file implements the actual merge algorithm.

## Risks
The code assumes overlay application may destroy the input buffers and defends against that with copies, but a failure still leaves no partial recovery path. Overlay application also strongly depends on the base tree exposing `/__symbols__`; the tool emits a targeted hint when that node is missing. Buffer growth is fixed-step, so very large overlays may require many retries.

## Test/Build Signals
`sources/dtc/meson.build` builds `fdtoverlay` as an installed executable when tools are enabled. There are no file-local tests here; the strongest build signal is successful linking against `libfdt` and the shared `util` dependency.
