# Research: sources/cmake/Utilities/cmcurl/lib/ftplistparser.h

## Purpose
Declares the FTP LIST parsing callback, parser lifecycle helpers, wildcard state enum, and wildcard bookkeeping structure used by curl’s FTP wildcard download feature.

## Important APIs/Data Structures
- `Curl_ftp_parselist(...)`: write callback that parses streamed LIST data.
- `struct ftp_parselist_data`: forward declaration for parser state.
- `Curl_ftp_parselist_geterror(...)`
- `Curl_ftp_parselist_data_alloc()`
- `Curl_ftp_parselist_data_free(...)`
- `typedef enum wildcard_states`
  - `CURLWC_CLEAR`, `CURLWC_INIT`, `CURLWC_MATCHING`, `CURLWC_DOWNLOADING`, `CURLWC_CLEAN`, `CURLWC_SKIP`, `CURLWC_ERROR`, `CURLWC_DONE`
- `typedef void (*wildcard_dtor)(void *ptr)`
- `struct WildcardData`
  - wildcard path and pattern
  - file list of parsed matches
  - protocol-specific `ftp_wc` payload
  - destructor hook
  - current wildcard state
- `Curl_wildcard_init()` and `Curl_wildcard_dtor()`

## Control Flow
- The enum encodes a higher-level wildcard loop distinct from the lower FTP protocol FSM:
  - initialize parser
  - parse LIST into candidate files
  - download or skip matching files one at a time
  - clean up and terminate
- The header also defines a disabled-build macro so callers can safely use `Curl_wildcard_dtor(x)` as a no-op when FTP is not compiled in.

## Dependencies
- `curl_setup.h`
- `Curl_llist` via downstream includes
- forward declarations for `struct ftp_wc` and `struct Curl_easy`
- gated by `CURL_DISABLE_FTP`

## Integration Points
- `ftp.c` is the main consumer, especially `wc_statemach()`.
- `ftplistparser.c` implements the parser and wildcard lifecycle declared here.
- User-facing wildcard callbacks (`chunk_bgn`, `chunk_end`, fnmatch) interact with state tracked in `WildcardData`.

## Risks
- The wildcard state machine is spread across this header and `ftp.c`; semantic drift between enum values and implementation branches would be hard to spot.
- `WildcardData.filelist` ownership depends on `Curl_wildcard_dtor()` running; leaks or stale callback pointers can follow if callers bypass the intended cleanup path.

## Test/Build Signals
- Build-time signal includes the stub `#define Curl_wildcard_dtor(x)` for non-FTP builds.
- Runtime confidence comes from wildcard FTP tests that step through every state, including skip and error cases.
