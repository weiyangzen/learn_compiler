# Research: sources/cmake/Utilities/cmcurl/lib/ftplistparser.c

## Purpose
Parses FTP `LIST` responses into structured file metadata for wildcard downloads. The parser is a streaming finite-state machine that recognizes Unix-style and Windows NT-style directory listings, stores each entry in `curl_fileinfo`, and filters matches using fnmatch.

## Important APIs/Data Structures
- `struct ftp_parselist_data`
  - OS type discriminator (`UNKNOWN`, `UNIX`, `WIN_NT`)
  - nested FSM state for Unix and NT formats
  - parse error code
  - current in-progress `struct fileinfo`
  - current token length/offset and offsets for filename/user/group/time/perm/symlink target
- Public/internal APIs:
  - `Curl_ftp_parselist(char *buffer, size_t size, size_t nmemb, void *connptr)`
  - `Curl_ftp_parselist_geterror(struct ftp_parselist_data *pl_data)`
  - `Curl_ftp_parselist_data_alloc()`
  - `Curl_ftp_parselist_data_free()`
  - `Curl_wildcard_init()`
  - `Curl_wildcard_dtor()`
- Key helpers:
  - `ftp_pl_get_permission`
  - `ftp_pl_insert_finfo`
  - `unix_filetype`
  - `parse_unix_*`
  - `parse_winnt`

## Control Flow
- Wildcard support setup:
  - `Curl_wildcard_init()` initializes the file list and puts wildcard state into `CURLWC_INIT`.
  - `Curl_wildcard_dtor()` frees parser-owned FTP wildcard data, destroys the file list, clears path/pattern, and releases the wildcard object.
- Parser lifecycle:
  - `Curl_ftp_parselist_data_alloc()` returns zero-initialized parser state.
  - `Curl_ftp_parselist()` is installed as a write callback while LIST output is streamed in.
- Streaming parse:
  - On first data byte, the parser infers OS style: digit means NT, otherwise Unix.
  - For each input character:
    - ensure an in-progress `fileinfo` exists
    - append the byte into `fileinfo->buf`
    - dispatch to `parse_unix()` or `parse_winnt()`
  - Completed line parsing terminates substrings in-place, sets `curl_fileinfo` flags/fields, and hands the entry to `ftp_pl_insert_finfo()`.
- Unix parser:
  - recognizes optional `total` lines,
  - decodes file type and permission string,
  - parses hardlink count, user, group, size, date/time,
  - parses filenames or `name -> target` symlink records.
- Windows NT parser:
  - parses fixed-shape date and time,
  - distinguishes `<DIR>` from numeric size,
  - captures filename.
- Match insertion:
  - `ftp_pl_insert_finfo()` converts stored offsets into string pointers within the dynamic buffer,
  - chooses user fnmatch callback or `Curl_fnmatch`,
  - filters by wildcard pattern,
  - rejects symlink targets containing nested `" -> "` ambiguity,
  - appends accepted entries to `WildcardData.filelist`, otherwise destroys them.
- Error handling:
  - The first parse or allocation failure is stored in `parser->error`.
  - Subsequent callback invocations early-exit until higher-level wildcard logic inspects the saved error.

## Dependencies
- `fileinfo.h`, `llist.h`, `ftp.h`, `ftp-int.h`, `ftplistparser.h`
- `curl_fnmatch.h` for pattern matching
- `multiif.h` for callback-state tracking
- `curlx/strparse.h` and `curl_ctype`-style predicates for token parsing
- FTP builds only

## Integration Points
- `ftp.c` installs `Curl_ftp_parselist` as the transfer write callback during wildcard LIST processing.
- Parsed `curl_fileinfo` entries are delivered to wildcard chunk callbacks in `ftp.c`.
- `Curl_wildcard_dtor()` participates in broader wildcard object cleanup across the transfer engine.

## Risks
- LIST formats are server-dependent and underspecified; this parser handles common Unix and NT styles but can reject unusual server formats with `CURLE_FTP_BAD_FILE_LIST`.
- The parser stores pointers into a dynamic buffer after tokenization; any accidental buffer mutation after finalization would corrupt those pointers.
- OS detection based on the first character is heuristic and could misclassify exotic listings.
- Symlink parsing deliberately rejects some ambiguous names to avoid confusing target extraction.

## Test/Build Signals
- The file documents the supported LIST examples at the top, which serves as a concise behavioral contract.
- Good verification signals are wildcard FTP tests covering Unix files, symlinks, Windows listings, malformed permissions, empty match sets, callback filters, and out-of-memory cleanup.
