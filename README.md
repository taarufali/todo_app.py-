# todo_app.py-
complex
```python
todo_list = {}

def show_menu():
    print("\n=== TO-DO LIST MENU ===")
    print("1. View tasks")
    print("2. Add task")
    print("3. Remove task")
    print("4. Mark task as done")
    print("5. Exit")

def view_tasks():
    if not todo_list:
        print("No tasks added yet.")
    else:
        for task, status in todo_list.items():
            print(f"- {task} [{'Done' if status else 'Pending'}]")

def add_task():
    task = input("Enter a task: ")
    if task in todo_list:
        print("Task already exists.")
    else:
        todo_list[task] = False
        print("Task added.")

def remove_task():
    task = input("Enter task to remove: ")
    if task in todo_list:
        del todo_list[task]
        print("Task removed.")
    else:
        print("Task not found.")

def mark_done():
    task = input("Enter task to mark as done: ")
    if task in todo_list:
        todo_list[task] = True
        print("Task marked as done.")
    else:
        print("Task not found.")

while True:
    show_menu()
    choice = input("Choose an option (1-5): ")
