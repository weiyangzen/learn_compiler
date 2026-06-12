# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_format_cpio.c

## Purpose
This file implements libarchive read support for multiple `cpio` families: POSIX odc (`070707`), afio large ASCII (`070727`), SVR4 newc/CRC (`070701`/`070702`), and legacy binary big-endian/little-endian variants. It also manages pathname conversion, padding, trailer detection, symlink bodies, and hardlink reconstruction.

## Important APIs and data structures
- `archive_read_support_format_cpio(...)`: allocates `struct cpio`, installs callbacks.
- `archive_read_format_cpio_bid(...)`: identifies the archive family and assigns the appropriate header parser through a function pointer.
- `archive_read_format_cpio_options(...)`: supports `compat-2x`, `hdrcharset`, and `pwb`.
- `archive_read_format_cpio_read_header(...)`: parses one entry header, reads the pathname, special-cases symlinks, stops on `TRAILER!!!`, and records hardlinks.
- `archive_read_format_cpio_read_data(...)` / `..._skip(...)`: stream file bodies and consume format-dependent padding.
- `archive_read_format_cpio_cleanup(...)`: frees the hardlink tracking list and state.

Core file-local state:
- `struct cpio`
  - `read_header`: function pointer for the chosen variant parser.
  - `links_head`: linked list used to reconstruct hardlinks by `(dev, ino)`.
  - `entry_bytes_remaining`, `entry_bytes_unconsumed`, `entry_offset`, `entry_padding`: streaming state.
  - `opt_sconv`, `sconv_default`, `init_default_conversion`: pathname/symlink conversion controls.
  - `option_pwb`: compatibility knob for legacy binary mode bits.
- `struct links_entry`: linked-list node storing remaining hardlink count, `(dev, ino)`, and original pathname.

Header parsers and search helpers:
- `header_newc`, `header_odc`, `header_afiol`, `header_bin_le`, `header_bin_be`.
- `find_newc_header`, `find_odc_header`: resynchronization scanners that can skip junk bytes and warn.
- Numeric parsers: `atol8`, `atol16`, `atol16u`, `le4`, `be4`.

## Control flow
1. Registration installs the format callbacks.
2. Bid inspects the first 6 bytes:
   - text magics choose odc/newc parsers,
   - binary magic selects endian-specific binary parsers,
   - bid strength is higher for textual formats than binary ones.
3. Each header read:
   - chooses a string conversion object,
   - calls the selected parser to populate metadata and obtain name length/padding,
   - reads and converts the pathname,
   - consumes the pathname and name padding,
   - if the entry is a symlink, reads the link body immediately and stores it as the symlink target,
   - returns `ARCHIVE_EOF` when the pathname is `TRAILER!!!`,
   - updates hardlink bookkeeping via `record_hardlink`.
4. Body reads are direct look-ahead slices until `entry_bytes_remaining` reaches zero, then the reader consumes file padding and returns EOF for the entry.
5. Skip fast-forwards payload, pending unconsumed bytes, and padding.
6. Cleanup releases the hardlink map.

## Dependencies
- Internal headers: `archive.h`, `archive_entry.h`, `archive_entry_locale.h`, `archive_private.h`, `archive_read_private.h`.
- No optional compression libraries; all format logic is implemented in-file.
- Uses libarchive string conversion APIs and entry setters extensively.

## Integration points
- The function-pointer parser model keeps the streaming/read loop common while allowing format-specific fixed-header parsing.
- Resynchronization scanners can recover from leading garbage and return `ARCHIVE_WARN`, which higher layers can surface without aborting extraction.
- Hardlink reconstruction is stateful across entries, so correct behavior depends on header order and persistent `links_head` bookkeeping.
- The `pwb` option intentionally mutates legacy binary mode handling to match historical expectations.

## Risks
- `070702` is recognized as CRC-bearing newc, but this file does not actually validate the CRC; the source comments explicitly mark that as TODO.
- Search-based resynchronization can accept damaged inputs after skipping bytes, which is useful for recovery but broadens the parser's tolerance surface.
- Symlink payloads are read eagerly and capped at 1 MiB; malformed larger values cause fatal rejection.
- Hardlink reconstruction depends on valid pathnames and stable `(dev, ino)` values; malformed metadata can produce wrong linkage or hard failure.
- The binary `pwb` compatibility option deliberately rewrites mode bits and can change file-type interpretation.

## Test/build signals
- There are no optional feature gates in this file; support for all listed cpio variants is compiled from the source itself.
- High-value coverage includes:
  - odc/newc/newc+CRC/afio/binary endian variants,
  - `TRAILER!!!`,
  - symlink entries,
  - multi-link files,
  - archives with leading junk that trigger header resynchronization warnings.
- A notable behavioral gap to test explicitly is that `070702` archives are accepted without body CRC verification.
