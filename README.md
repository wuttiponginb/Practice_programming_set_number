count = 0
set_number = []
while count < 10:
    number = int(input("Enter a number: "))
    set_number.append(number)
    count = count + 1
print(f"ตัวเลขทั้งหมด: {set_number}")
print(f"ตัวเลขที่ไม่ซ้ำกัน: {set(set_number)}")
print(f"ตัวเลขทั้งหมด: {len(set_number)}")
print(f"จำนวนตัวเลขที่ไม่ซ้ำ: {len(set(set_number))}")
