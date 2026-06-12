# Research: sources/gcc/contrib/sarif-listener.py

## Purpose
Runs a simple threaded Unix-domain socket server that prints incoming SARIF notifications, serving as an example listener for GCC SARIF socket output.

## Important APIs/Data Structures
`MyHandler` subclasses `StreamRequestHandler` and reads the full request body from `self.rfile`. `ThreadedUnixStreamServer` combines `ThreadingMixIn` and `UnixStreamServer` so each client can be handled concurrently.

## Control Flow
When run as `__main__`, the script creates a temporary directory, places a socket file inside it, prints the socket path, and then calls `serve_forever()`. Each accepted connection is read fully and dumped to stdout.

## Dependencies
Uses Python stdlib modules `pathlib`, `socketserver`, and `tempfile`. It requires a platform that supports Unix-domain sockets.

## Integration Points
This is sample tooling for developers experimenting with GCC SARIF emission over sockets. Other tools can connect to the printed socket path and send serialized notifications.

## Risks
The socket path lives in a temporary directory, so it disappears when the process exits and is unsuitable for stable integration without adaptation. The handler does no framing, validation, or size limiting, so large writes are read into memory and printed raw.

## Test/Build Signals
No tests are included. The startup message exposing the socket path and visible printed notifications are the effective smoke test.
