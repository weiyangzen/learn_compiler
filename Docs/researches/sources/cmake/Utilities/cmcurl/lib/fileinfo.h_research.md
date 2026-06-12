# Research: sources/cmake/Utilities/cmcurl/lib/fileinfo.h

## Purpose
Declares the internal file-metadata wrapper used by curl’s FTP LIST parsing and wildcard download machinery. It extends the public `curl_fileinfo` view with list-linkage and owned backing storage.

## Important APIs/Data Structures
- `struct fileinfo`
  - `struct curl_fileinfo info`: public-facing metadata fields populated by the parser.
  - `struct Curl_llist_node list`: intrusive node used to chain parsed entries in wildcard lists.
  - `struct dynbuf buf`: backing store for parsed line text and nul-terminated substrings referenced by `info`.
- `Curl_fileinfo_alloc()`
- `Curl_fileinfo_cleanup(struct fileinfo *finfo)`

## Control Flow
- This header contains no runtime logic; it defines the ownership model used by parser code:
  - parse a LIST line into `buf`
  - store offsets into `buf`
  - expose pointers inside `buf` through `curl_fileinfo`
  - clean up wrapper and buffer together

## Dependencies
- `llist.h` for intrusive list nodes.
- `curlx/dynbuf.h` for dynamic string storage.
- `curl_setup.h` and the public curl types transitively included through the build.

## Integration Points
- `ftplistparser.c` is the primary producer and consumer of this structure.
- `ftp-int.h` forward-declares parser state that ultimately carries `fileinfo` instances through wildcard matching.
- Any wildcard callback receiving `curl_fileinfo` is indirectly observing storage owned by this wrapper.

## Risks
- The design relies on pointer stability inside `buf`; any reallocation before offsets are finalized would invalidate derived pointers, so the parser computes final pointers only after line completion.
- The public `curl_fileinfo` lifetime is shorter than it may look, because it is tied to the wrapper object and wildcard list management.

## Test/Build Signals
- Header-only build signal: FTP-enabled builds must see `struct curl_fileinfo`, `Curl_llist_node`, and `dynbuf` definitions consistently.
- Runtime validation comes indirectly from LIST parsing, wildcard filtering, and cleanup paths rather than standalone tests in this file.
