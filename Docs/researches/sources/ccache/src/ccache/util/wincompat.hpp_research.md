# Research: sources/ccache/src/ccache/util/wincompat.hpp
## Purpose
This header centralizes Windows compatibility macros, constant definitions, include ordering, and portability shims needed by the rest of the util layer.

## Important APIs/Data Structures
It defines POSIX-like constants such as `STDIN_FILENO`, `S_IRUSR`, `S_ISREG`, `O_BINARY`, and `DLLIMPORT`, includes the required Windows system headers in a safe order, and blocks accidental `execv` use on Windows.

## Control Flow
There is no runtime control flow. The file’s effect is entirely at preprocessing/compile time, selecting a large Windows compatibility surface under `_WIN32` and a small `DLLIMPORT` definition otherwise.

## Dependencies
The Windows branch pulls in `<sys/stat.h>`, `<direct.h>`, `<fcntl.h>`, `<io.h>`, `<process.h>`, Winsock, `windows.h`, `bcrypt.h`, and `ntstatus.h`.

## Integration Points
Many files in this subset include `wincompat.hpp` to normalize file-descriptor, mode-bit, and system-header behavior across platforms.

## Risks
This header is high leverage: mistakes here can affect many unrelated modules. Include ordering is especially sensitive because Winsock and Windows headers notoriously conflict.

## Test/Build Signals
The strongest signal is simply successful Windows compilation of the dependent util modules. The header also documents past incompatibilities by the number of local shims it defines.
